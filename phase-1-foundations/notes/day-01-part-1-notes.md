# Day 1 · Part 1 Notes: The Android Platform Stack and How the Phone Boots

> [⬅ Day 1 full lesson](../day-01-platform-and-app-startup.md) · [⬅ Roadmap](../../README.md)

---

## 🎯 What you will be able to do after this part

- Draw the five layers of Android from memory and say what lives in each one.
- Explain why calling a system service is an **IPC call into another process**.
- Walk through the boot chain from the power button to Zygote.
- Explain **why** apps are forked from Zygote, and what "copy-on-write" buys us.

---

## 1. The five layers of Android

![Android platform stack](../images/day01-stack.png)

### Explained in words

Think of Android as a **company building**.

- **Layer 1, Apps** are the **customers** at the front desk. Your app, the Launcher, System UI (status bar, notifications) and Chrome are all just apps. Each one runs in **its own Linux process with its own Linux user ID**. That is the sandbox: app A cannot read app B's memory or files, because to the kernel they are different users.

- **Layer 2, Framework services** are the **staff offices**. `ActivityManagerService` manages processes, `ActivityTaskManagerService` manages activities and tasks, `PackageManagerService` knows every installed app, and `WindowManagerService` decides which window is on screen. The important fact: **all of these run together inside one process called `system_server`.** They are not inside your app.

- **Layer 3, Runtime and native libraries** are the **tools** the staff use. **ART** (Android Runtime) executes your Kotlin/Java bytecode. Native C/C++ libraries do the heavy lifting: Skia draws graphics, SQLite stores data, the media framework decodes video, and Bionic is Android's version of the C library.

- **Layer 4, HAL** is the **adapter plug**. Every phone maker uses different camera chips, audio chips and sensors. The HAL defines one standard interface per hardware type, so the framework above it doesn't care which chip is inside.

- **Layer 5, Linux kernel** is the **building's foundation and security**. It schedules threads, manages memory, enforces SELinux security rules and runs device drivers. It also contains the **Binder driver**, which is how every layer above talks across process boundaries.

### 📝 Note: the one idea to remember

> Your app and the system services live in **different processes**. Every time you "talk to the system", you are making a **Binder IPC call**.

---

## 2. What really happens when you call a system service

![Binder call from your app to system_server](../images/day01-binder.png)

### Explained in words

When you write:

```kotlin
val am = getSystemService(ActivityManager::class.java)
val processes = am.runningAppProcesses
```

it looks like a normal method call, but here is what really happens, step by step:

1. `getSystemService()` does **not** give you the real service. It gives you a **proxy**: a small object in your process that knows how to forward calls.
2. The proxy **packs** your arguments into a `Parcel` (a flat byte buffer).
3. It calls `transact()` on the Binder driver. **Your calling thread now blocks and waits.** If this is the main thread, your UI is frozen until the reply comes back.
4. The kernel's Binder driver wakes up one of the **Binder threads** inside `system_server`.
5. `ActivityManagerService` checks **who is calling** (your UID) and whether you have permission, then builds the answer.
6. It writes the result into a reply `Parcel`.
7. The Binder driver copies the reply back into your process.
8. The proxy unpacks it and returns a normal `List` to your code.

### 📝 Notes: why this matters in real apps

- **It can be slow.** If `system_server` is busy, your thread waits. Calling `PackageManager` repeatedly on the main thread during startup is a classic hidden cause of slow launches and ANRs.
- **There's a size limit.** The Binder transaction buffer is about **1 MB per process**, shared by all calls in flight. Sending a huge `Bundle` (for example, a big list in `onSaveInstanceState`) throws `TransactionTooLargeException`.
- **Security comes for free.** The kernel tells the service the caller's real UID, and an app can't fake it. That is how permission checks are enforced.

---

## 3. From power button to Zygote

![Android boot chain](../images/day01-boot.png)

### Explained in words

1. **Boot ROM**: code burned into the chip. It runs first and finds the bootloader.
2. **Bootloader**: verifies the kernel is signed and trusted (verified boot), then loads it.
3. **Linux kernel**: sets up memory, drivers and scheduling, then starts the very first user-space process, `init`, with **process ID 1**.
4. **init**: reads its script files (`init.rc`) and starts the core background programs (daemons):
   - **servicemanager**: the "phone book" of Binder. Every system service registers its name here, and clients look names up here.
   - **surfaceflinger**: takes the windows from every app and composites them into the final image on screen.
   - **Zygote**: the parent of every Java/Kotlin process.
5. **Zygote** starts ART **once**, preloads thousands of framework classes and common resources, then opens a socket and waits.
6. Zygote's first fork is **system_server**, which starts all the framework services and then launches the Launcher (your home screen).
7. From then on, whenever any app needs a process, `system_server` asks Zygote over its socket and Zygote **forks** a new one.

### 📝 Note

> `system_server` is itself a child of Zygote. If Zygote or `system_server` crashes, every app dies with it, and the phone does a "soft reboot". You see the boot animation again, but the kernel never restarted.

---

## 4. Why fork from Zygote? Copy-on-write

![Zygote fork and copy-on-write memory](../images/day01-fork.png)

### Explained in words

**Analogy:** Zygote is like a fully furnished **model apartment**. Instead of building and furnishing every new apartment from scratch, Android makes an instant photocopy of the model apartment. Every new tenant (app) moves in with the furniture already there. Nothing is physically duplicated until a tenant changes something. Only then does that one item get copied for them.

In technical terms:

- When Zygote calls `fork()`, the new child process **shares all of Zygote's memory pages** with Zygote and with every other app forked from it.
- Pages are marked **copy-on-write**: as long as nobody writes to a page, one physical copy in RAM serves every app.
- The framework classes (`TextView`, `Activity`, `View`…), preloaded resources and fonts are mostly read-only, so they **stay shared**. That is a large amount of memory saved on every app.
- When an app **writes** to a page (creates objects, changes a static field), the kernel quietly makes a private copy of just that page for that app.

**Two big wins:**

| Win | Why |
|---|---|
| ⚡ **Fast startup** | The child already has ART running and framework classes loaded, so it skips that work. |
| 💾 **Less memory** | Shared framework pages exist once in RAM, not once per app, which is why dozens of apps can stay cached. |

After the fork, the child **specializes** itself: it switches to the app's UID, applies the app's SELinux label and storage view, and then runs `ActivityThread.main()`, which is where your app's life begins. That is Part 2.

### 📝 Deeper notes (senior level)

- There are usually **two Zygotes** on 64-bit devices (`zygote64` and `zygote` for 32-bit apps), plus a **WebView zygote** for WebView renderer processes.
- **USAP pool** (Android 10+): Zygote can keep a few already-forked "unspecialized" processes waiting, so a launch only has to specialize one, not fork it.
- What **breaks** sharing: anything that writes to those pages. Examples are the GC moving objects in the Zygote heap region, apps modifying preloaded static state, and every object your app allocates.

---

## ✅ Key takeaways

1. Android has 5 layers: **Apps → Framework services (`system_server`) → ART + native libs → HAL → Linux kernel**.
2. System services live in **another process**. `getSystemService()` returns a **Binder proxy**, and every call is blocking IPC.
3. Boot chain: **Boot ROM → Bootloader → Kernel → init → Zygote → system_server → Launcher**.
4. Zygote preloads the framework once, and every app is a **fork** of it.
5. **Copy-on-write** makes forks fast and lets all apps share framework memory.

---

## ❓ Quick check

1. When your app calls `getSystemService(ACTIVITY_SERVICE).getRunningAppProcesses()`, which process actually does the work, and how does the call get there?
2. Two apps both use `android.widget.TextView`. Is that class's code loaded twice in RAM? Explain why or why not.

*Answer these in the project thread. Part 2 (cold start, from tap to first frame) comes next.*
