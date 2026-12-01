# Day 1: Android Platform Architecture and How an App Process Starts

> **Phase 1: Foundations** · 90 min · Prerequisites: none · [⬅ Back to roadmap](../README.md)

> 📒 **Teacher-style notes with diagrams:** [Part 1: Platform stack and boot](notes/day-01-part-1-notes.md)

## Why it matters

Almost every "advanced" Android topic (cold start time, process death, ANRs, Binder, memory pressure, why `Application.onCreate` runs twice in a multi-process app) traces back to one question: **what actually happens between tapping an icon and your first frame?** If you can draw this from memory, you can reason about the rest.

---

## 1. Mental model

### 1a. The platform stack

```mermaid
flowchart TB
    subgraph Apps["Apps (each in its own Linux process + UID)"]
        A1["Your app"]
        A2["Launcher"]
        A3["System UI"]
    end
    subgraph FW["Java/Kotlin API Framework"]
        F1["ActivityManagerService / ActivityTaskManagerService"]
        F2["PackageManagerService"]
        F3["WindowManagerService"]
        F4["Content providers, Notification, Location..."]
    end
    subgraph RT["Runtime + native libs"]
        R1["ART (AOT + JIT + profiles)"]
        R2["Native libs: libc (Bionic), SQLite, Skia, OpenGL/Vulkan, Media"]
    end
    HAL["Hardware Abstraction Layer (HIDL / AIDL HALs)"]
    K["Linux kernel: Binder driver, ashmem/memfd, lmkd (via PSI), SELinux, cgroups"]
    Apps -->|Binder IPC| FW
    FW --> RT
    RT --> HAL
    HAL --> K
```

Key idea: **system services live in a different process (`system_server`)**. Your app talks to them almost exclusively over **Binder**. `getSystemService()` returns a client-side proxy, not the service itself.

### 1b. From power-on to Zygote

```mermaid
flowchart LR
    BR[Boot ROM] --> BL[Bootloader] --> KER[Linux kernel] --> INIT["init (pid 1)<br>parses init.rc"]
    INIT --> SM[servicemanager]
    INIT --> SF[surfaceflinger]
    INIT --> Z["Zygote (app_process)<br>preloads classes + resources"]
    Z -->|fork| SS["system_server<br>AMS, ATMS, PMS, WMS..."]
    Z -->|fork on demand| APP[App processes]
```

### 1c. Cold start of your app (the sequence to memorize)

```mermaid
sequenceDiagram
    participant L as Launcher process
    participant ATMS as system_server (ATMS/AMS)
    participant Z as Zygote
    participant App as New app process
    L->>ATMS: startActivity(intent) [Binder]
    ATMS->>ATMS: resolve intent (PMS), check permissions, create ActivityRecord/Task
    ATMS->>Z: process not running, so request a new process (args over zygote socket)
    Z->>App: fork() (copy-on-write)
    App->>App: ActivityThread.main(): Looper.prepareMainLooper()
    App->>ATMS: attachApplication(IApplicationThread) [Binder]
    ATMS->>App: bindApplication(...) [oneway Binder]
    App->>App: makeApplication, attachBaseContext, ContentProviders onCreate, Application onCreate
    ATMS->>App: scheduleTransaction(LaunchActivityItem + ResumeActivityItem)
    App->>App: Activity.attach (PhoneWindow), then onCreate, onStart, onResume
    App->>App: WindowManager.addView, ViewRootImpl, first traversal and draw
    App-->>ATMS: first frame drawn, Displayed time logged
```

---

## 2. Simple example

Log the real order of callbacks yourself. Create a provider, an Application, and an Activity:

```kotlin
class App : Application() {
    override fun attachBaseContext(base: Context) {
        super.attachBaseContext(base)
        Log.d("Startup", "1. Application.attachBaseContext pid=${Process.myPid()}")
    }
    override fun onCreate() {
        super.onCreate()
        Log.d("Startup", "3. Application.onCreate process=${getProcessName()}") // API 28+
    }
}

class EarlyProvider : ContentProvider() {
    override fun onCreate(): Boolean {
        Log.d("Startup", "2. ContentProvider.onCreate")
        return true
    }
    // query/insert/update/delete/getType → return null / 0
}

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        Log.d("Startup", "4. Activity.onCreate, main looper = ${Looper.myLooper() == Looper.getMainLooper()}")
    }
}
```

Then run `adb shell am start -W -n your.pkg/.MainActivity` after `adb shell am force-stop your.pkg`. You get `TotalTime` / `WaitTime`, and logcat shows `ActivityTaskManager: Displayed your.pkg/.MainActivity: +412ms`.

**Expected order:** `attachBaseContext` → `ContentProvider.onCreate` → `Application.onCreate` → `Activity.onCreate`.

---

## 3. Real-world example

**Library auto-initialization and startup cost.** Firebase historically used `FirebaseInitProvider`, and many SDKs did the same: declare a `ContentProvider` in the library manifest so it is merged into your app and runs **before** `Application.onCreate`, with no code from you. Ten SDKs meant ten providers, each costing instantiation time on the main thread during cold start.

That is why Jetpack **App Startup** (`androidx.startup`) exists: one `InitializationProvider` that runs all `Initializer<T>` implementations in dependency order, and lets you disable an initializer via `tools:node="remove"` and call it lazily later.

```kotlin
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics = Analytics.init(context)
    override fun dependencies() = listOf(WorkManagerInitializer::class.java)
}
```

**Second real case: multi-process apps.** If you declare `android:process=":sync"` on a service, a *new process* is forked for it and **your `Application.onCreate` runs again in that process**. Teams often discover this when crash reporting, DI graphs, or databases initialize twice. Guard it:

```kotlin
override fun onCreate() {
    super.onCreate()
    if (getProcessName() != packageName) return  // only full init in main process
    initEverything()
}
```

---

## 4. Deep dive

### Why Zygote forks instead of starting a fresh VM
- Zygote boots ART once and **preloads** ~thousands of framework classes (`/system/etc/preloaded-classes`), common drawables/resources, and shared libraries.
- `fork()` gives the child those pages **copy-on-write**: startup skips class loading, and memory for the shared framework pages is shared across every app until written. This is a big reason a phone can keep dozens of processes cached.
- After the fork, the child "specializes": sets its UID/GID, SELinux context, mount namespace, and target SDK, then calls into `ActivityThread.main()`.
- **USAP pool** (Android 10+): Zygote can keep pre-forked "Unspecialized App Processes" waiting, so specialization skips the fork itself.
- There are 64-bit and 32-bit zygotes on devices that support both, plus a **WebView zygote** and **app zygote** (for `isolatedProcess` services that want a custom preload).

### ActivityThread is not a thread
`ActivityThread` is the class that owns the app's main thread. `main()`:
1. `Looper.prepareMainLooper()`.
2. Creates `ActivityThread` and calls `attach(false)`, which sends `IActivityManager.attachApplication(mAppThread)` over Binder. `mAppThread` is an `ApplicationThread` (a Binder stub) that `system_server` uses to call *back into* your process.
3. `Looper.loop()` forever. If it ever returns, the app throws `"Main thread loop unexpectedly exited"`.

Calls from `system_server` arrive on **Binder threads** in your process, and `ApplicationThread` posts them to the main thread's handler `H` (`BIND_APPLICATION`, `EXECUTE_TRANSACTION`, `RECEIVER`, `CREATE_SERVICE`…). This is why lifecycle callbacks run on the main thread.

### ClientTransaction (Android 9+)
Lifecycle is no longer a pile of separate messages like `LAUNCH_ACTIVITY`. ATMS sends a `ClientTransaction` containing callbacks (e.g. `LaunchActivityItem`) and a final lifecycle state request (`ResumeActivityItem`). `TransactionExecutor` on the client walks the activity through intermediate states (`onStart` between create and resume) so states are never skipped.

### Application creation
`handleBindApplication()` sets up the process (timezone, debuggable flags, `LoadedApk`, class loader), then `LoadedApk.makeApplication()` uses `AppComponentFactory` to instantiate your `Application`, calls `attach()` → `attachBaseContext()`, then **`installContentProviders()`**, then `Instrumentation.callApplicationOnCreate()`. That ordering is the reason providers run before `onCreate`.

### ART: how your code is executed
- APK contains DEX. On install, `dex2oat` may compile it. Modern ART uses a **hybrid**: start interpreted/JIT, record hot methods into a profile, then compile those methods AOT during idle maintenance (bg-dexopt).
- **Cloud profiles** (from Play) and **Baseline Profiles** (shipped by you) let the hot startup path be AOT-compiled from the first launch. That is why Baseline Profiles often cut cold start by 20 to 30%.
- Output files: `.odex` (compiled code), `.vdex` (verified DEX), `.art` (preinitialized class image).

### Process importance and the low memory killer
`ActivityManagerService` constantly computes each process's `oom_score_adj` (foreground ≈ 0, visible, perceptible, service, previous, cached up to 999). `lmkd` watches memory pressure (PSI on modern kernels) and kills from the highest score down. **Process death is normal**, not a crash: the user returns, Android recreates the task and your activity with the saved `Bundle`. We go deep on this on Day 3.

### Cold, warm, hot start
| Type | What already exists | What still runs |
|---|---|---|
| Cold | Nothing | Fork, `bindApplication`, `Application.onCreate`, activity creation, first frame |
| Warm | Process (activity destroyed) or activity recreated after process death with saved state | Activity `onCreate` onward |
| Hot | Process and activity in memory | `onStart`/`onResume`, maybe redraw |

---

## 5. Senior gotchas

- **Heavy `Application.onCreate` hurts every cold start**, including cold starts triggered by a broadcast, a `WorkManager` job or a push, where no UI is shown at all. Make init lazy or move it off the main thread.
- **`ContentProvider.onCreate` runs on the main thread** and blocks startup. Also note it runs before `Application.onCreate`, so your DI graph is not ready inside it.
- **Static singletons survive only as long as the process.** After process death they are reset while the back stack is restored, which is the classic "null user on resume" crash.
- **`Application` is not guaranteed to be the first code run** in a process: providers and `attachBaseContext` come first, and `AppComponentFactory` before all of them.
- Strict Mode or Perfetto on a cold start often shows `bindApplication` dominated by disk reads on the main thread (SharedPreferences, reading config files).

---

## 6. Questions for you

Answer in the thread. I will review each answer and push back where a senior interviewer would.

**Warm-up**
1. List the layers of the Android platform stack and give one concrete component in each.
2. What is the order of `Application.attachBaseContext`, `Application.onCreate`, `ContentProvider.onCreate`, and `Activity.onCreate`? Why is it in that order?

**Core**
3. Walk me through, step by step, what happens from tapping a launcher icon to the first frame on screen for an app whose process is not running. Name the processes involved.
4. Why does Android fork new apps from Zygote instead of starting a fresh ART instance? What is shared after the fork, and what breaks that sharing?
5. `ActivityThread` is "not a thread". What is it, and how does a call from `system_server` end up as `onCreate` on your main thread?

**Staff**
6. Your app has a `:sync` process for a service. Crash reporting shows the database being opened twice and occasional `SQLiteDatabaseLockedException`. Explain the cause and two ways to fix it.
7. A PM says cold start went from 600 ms to 1.4 s after adding three SDKs, none of which you call at startup. How do you find out where the time went, and how do you fix it without removing the SDKs?
8. Explain how Baseline Profiles improve startup, in terms of what ART does with and without them.
9. A user leaves your app on a form screen, opens the camera for 10 minutes, and comes back. The form is restored but your `UserSession` singleton is null and the app crashes. Explain exactly what happened at the process level and how you design against it.

10. You own startup performance for an app with 40 feature teams, and every team wants its SDK initialized "early". Design the policy, tooling and CI guardrails that keep cold start under budget for the next two years. How do you get teams to adopt it without being able to order them to?

---

## 7. Build it yourself

**Lab: trace and budget your own cold start.**

1. In `labs/day-01/`, create a small app with an `Application`, two `ContentProvider`s that each sleep 150 ms, and one `Activity`.
2. Measure with `adb shell am start -W` (10 runs, report the median) and capture a Perfetto trace. Find `bindApplication` and `activityStart` slices.
3. Replace the providers with one `androidx.startup` initializer that runs lazily, and measure again.
4. Add a startup budget check: a Macrobenchmark `StartupTimingMetric` test that fails if the median goes above a threshold you choose.

Write down the before and after numbers. You will reuse this setup on Day 69.

---

## 8. Further reading

- [Platform architecture](https://developer.android.com/guide/platform)
- [App startup time](https://developer.android.com/topic/performance/vitals/launch-time)
- [App Startup library](https://developer.android.com/topic/libraries/app-startup)
- [Processes and app lifecycle](https://developer.android.com/guide/components/activities/process-lifecycle)
- [Baseline Profiles overview](https://developer.android.com/topic/performance/baselineprofiles/overview)
- AOSP source to skim: `ActivityThread.java`, `ZygoteInit.java`, `ActivityTaskManagerService.java`, `TransactionExecutor.java` on [cs.android.com](https://cs.android.com)
