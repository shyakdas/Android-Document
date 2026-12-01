<div align="center">

# 🤖 Android: Zero to Hero

### A 60-day senior revision roadmap, from platform basics to Android system design

![Days](https://img.shields.io/badge/days-60-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Daily](https://img.shields.io/badge/daily-90%20min-4285F4?style=for-the-badge&logo=clockify&logoColor=white)
![Phases](https://img.shields.io/badge/phases-6-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Level](https://img.shields.io/badge/level-senior-FF6F00?style=for-the-badge)

*Every "basic" topic, taken one level deeper than the interview answer: how it really works inside the framework.*

</div>

---

## 📑 Contents

- [How to use this repo](#how-to-use)
- [Roadmap at a glance](#roadmap)
- [Phase 1 · Foundations](#phase-1)
- [Phase 2 · Kotlin and concurrency](#phase-2)
- [Phase 3 · UI: Views to Compose](#phase-3)
- [Phase 4 · Architecture, data and libraries](#phase-4)
- [Phase 5 · Quality, performance and security](#phase-5)
- [Phase 6 · Android system design](#phase-6)
- [Sources](#sources)

---

<a id="how-to-use"></a>

## 🧭 How to use this repo

### ⏱️ Your 90-minute day

| Block | Time | What you do |
|:---:|:---:|---|
| 🧠 | 10 min | Read **Why it matters** and study the **diagram**. Try to redraw it from memory. |
| 💻 | 20 min | Run the **simple example**. Change it and break it. |
| 🏭 | 15 min | Read the **real-world example** and map it to an app you have shipped. |
| 🔬 | 25 min | Work through the **deep dive**, with AOSP source open on [cs.android.com](https://cs.android.com). |
| ❓ | 20 min | Answer the **questions** in writing, then get them reviewed. |

### 📄 Every day file has the same shape

```
1. Why it matters        → one-line reason a senior engineer should care
2. Mental model diagram  → Mermaid, renders right here on GitHub
3. Simple example        → smallest code that shows the idea
4. Real-world example    → how it shows up in production apps
5. Deep dive             → framework internals, AOSP classes, edge cases
6. Senior gotchas        → the bugs and trade-offs experience teaches
7. Questions for you     → warm-up · core · senior
8. Further reading
```

> 🔁 **Every 7th day is a review and mock interview day**: mixed questions from the week, one small coding exercise, and a recap diagram.

### 🗂️ Folder layout

```
📁 phase-1-foundations/
   └── day-01-platform-and-app-startup.md
📁 phase-2-kotlin-concurrency/
📁 phase-3-ui/
📁 phase-4-architecture-data/
📁 phase-5-quality-performance-security/
📁 phase-6-system-design/
```

**Legend:** ✅ written · 📝 coming next · 🔁 review day · 🏗️ system design

---

<a id="roadmap"></a>

## 🗺️ Roadmap at a glance

```mermaid
flowchart LR
    P1["🧱 Phase 1<br/>Foundations<br/>Days 1–10"]
    P2["🟣 Phase 2<br/>Kotlin + Concurrency<br/>Days 11–20"]
    P3["🎨 Phase 3<br/>UI: Views → Compose<br/>Days 21–30"]
    P4["🏛️ Phase 4<br/>Architecture + Data<br/>Days 31–42"]
    P5["🛡️ Phase 5<br/>Quality + Perf + Security<br/>Days 43–50"]
    P6["🏗️ Phase 6<br/>System Design<br/>Days 51–60"]
    P1 --> P2 --> P3 --> P4 --> P5 --> P6
    style P1 fill:#3DDC84,color:#000
    style P2 fill:#7F52FF,color:#fff
    style P3 fill:#4285F4,color:#fff
    style P4 fill:#F4B400,color:#000
    style P5 fill:#DB4437,color:#fff
    style P6 fill:#FF6F00,color:#fff
```

| Phase | Days | Focus | You come out able to… |
|:---:|:---:|---|---|
| 🧱 1 | 1–10 | Platform, components, threading, IPC | Draw app startup, the lifecycle and Binder from memory |
| 🟣 2 | 11–20 | Kotlin internals, coroutines, Flow, JVM | Explain the coroutine state machine and Flow operators under the hood |
| 🎨 3 | 21–30 | Rendering, Views, Compose internals | Debug jank and unnecessary recomposition with confidence |
| 🏛️ 4 | 31–42 | Architecture, DI, networking, storage | Justify architecture choices and build offline-first data layers |
| 🛡️ 5 | 43–50 | Testing, memory, startup, size, security | Profile, optimize and harden a production app |
| 🏗️ 6 | 51–60 | Mobile system design | Drive a 45-minute senior system design interview |

---

<a id="phase-1"></a>

## 🧱 Phase 1 · Foundations, deeper than you remember

> **Goal:** know what the framework is actually doing under every component you use daily.

| Day | Status | Topic | Key ideas |
|:---:|:---:|---|---|
| 01 | ✅ | [**Platform architecture and how an app process starts**](phase-1-foundations/day-01-platform-and-app-startup.md) | Zygote, ART, `ActivityThread`, cold/warm/hot start |
| 02 | 📝 | **Application, Context and its family** | `ContextImpl`, `ContextWrapper`, which context when, leaks |
| 03 | 📝 | **Activity lifecycle, tasks and process death** | Back stack, launch modes, saved state, recreation |
| 04 | 📝 | **Fragments** | Lifecycle vs view lifecycle, `FragmentManager`, result APIs |
| 05 | 📝 | **Intents, PendingIntent and deep links** | Intent resolution, mutability flags, App Links |
| 06 | 📝 | **Services** | Started vs bound, foreground service types, Android 14+ rules |
| 07 | 🔁 | **Review + mock interview #1** | Days 1–6 |
| 08 | 📝 | **BroadcastReceivers and ContentProviders** | Implicit broadcast limits, provider init order |
| 09 | 📝 | **Looper, Handler, MessageQueue, Choreographer** | Main thread, idle handlers, sync barriers, ANRs |
| 10 | 📝 | **Binder and IPC** | AIDL, Messenger, `ServiceManager`, oneway calls |

<a id="phase-2"></a>

## 🟣 Phase 2 · Kotlin and concurrency, mastered

> **Goal:** read Kotlin like bytecode and reason about coroutines without guessing.

| Day | Status | Topic | Key ideas |
|:---:|:---:|---|---|
| 11 | 📝 | **Kotlin language deep dive** | `inline`, `reified`, value classes, sealed types, delegation |
| 12 | 📝 | **Kotlin under the hood** | Lambdas, extensions, `object`, companion and null-safety in bytecode |
| 13 | 📝 | **Coroutines 1: suspend and the state machine** | CPS transform, `Continuation`, suspension points |
| 14 | 🔁 | **Review + mock interview #2** | Days 8–13 |
| 15 | 📝 | **Coroutines 2: structured concurrency** | `Job` tree, scopes, cancellation, exception handling |
| 16 | 📝 | **Coroutines 3: dispatchers and testing** | `withContext`, thread pools, `runTest`, test dispatchers |
| 17 | 📝 | **Flow 1: cold flows and operators** | `flowOn`, `buffer`, `conflate`, `collectLatest` |
| 18 | 📝 | **Flow 2: hot flows** | `StateFlow`, `SharedFlow`, `stateIn`, `callbackFlow`, lifecycle collection |
| 19 | 📝 | **JVM essentials for Android** | JMM, `volatile`, locks, GC in ART, reference types |
| 20 | 📝 | **Generics, variance and collections** | `in`/`out`, star projection, sequences vs collections |

<a id="phase-3"></a>

## 🎨 Phase 3 · UI from Views to Compose

> **Goal:** understand every frame from input event to pixels, in both UI toolkits.

| Day | Status | Topic | Key ideas |
|:---:|:---:|---|---|
| 21 | 🔁 | **Review + mock interview #3** | Days 15–20 |
| 22 | 📝 | **View system internals** | Measure, layout, draw; `invalidate` vs `requestLayout`; custom views |
| 23 | 📝 | **Touch dispatch and RecyclerView internals** | Event interception, nested scrolling, recycler pools, `DiffUtil` |
| 24 | 📝 | **The rendering pipeline** | VSync, RenderThread, hardware acceleration, jank, overdraw |
| 25 | 📝 | **Compose 1: composition and state** | Recomposition, slot table, snapshot system |
| 26 | 📝 | **Compose 2: stability and side effects** | `remember`, `derivedStateOf`, effects, strong skipping |
| 27 | 📝 | **Compose 3: layout and performance** | Phases, modifier internals, custom layouts, lazy lists |
| 28 | 🔁 | **Review + mock interview #4** | Days 22–27 |
| 29 | 📝 | **Navigation and adaptive UI** | Compose/Fragment navigation, multi-module nav, large screens |
| 30 | 📝 | **Theming, accessibility and insets** | Material 3, a11y, localization, edge-to-edge |

<a id="phase-4"></a>

## 🏛️ Phase 4 · Architecture, data and libraries

> **Goal:** design the layers of a modern app and know what your libraries do for you.

| Day | Status | Topic | Key ideas |
|:---:|:---:|---|---|
| 31 | 📝 | **Architecture principles** | SOLID, clean architecture, MVC/MVP/MVVM/MVI, UDF |
| 32 | 📝 | **ViewModel and Lifecycle internals** | `ViewModelStore`, `SavedStateHandle`, lifecycle owners |
| 33 | 📝 | **Dependency injection** | Dagger/Hilt components and scopes, codegen, Koin comparison |
| 34 | 📝 | **Design patterns in Android** | Builder, Factory, Observer, Adapter, Repository, Strategy |
| 35 | 🔁 | **Review + mock interview #5** | Days 29–34 |
| 36 | 📝 | **Networking** | OkHttp interceptors and pooling, Retrofit internals, serialization |
| 37 | 📝 | **Persistence** | Room codegen, SQLite, DataStore vs SharedPreferences |
| 38 | 📝 | **Offline-first and paging** | Single source of truth, sync, conflicts, Paging 3 |
| 39 | 📝 | **Background work** | WorkManager internals, constraints, Doze, standby buckets |
| 40 | 📝 | **Image loading** | Glide/Coil cache layers, bitmap memory, downsampling |
| 41 | 📝 | **Modularization and Gradle** | Feature/core modules, build logic, KSP vs KAPT, build speed |
| 42 | 🔁 | **Review + mock interview #6** | Days 36–41 |

<a id="phase-5"></a>

## 🛡️ Phase 5 · Quality, performance and security

> **Goal:** ship apps that are fast, small, stable and safe, and prove it with data.

| Day | Status | Topic | Key ideas |
|:---:|:---:|---|---|
| 43 | 📝 | **Testing** | Unit, integration, UI (Espresso, Compose), fakes vs mocks |
| 44 | 📝 | **Memory** | Leaks, LeakCanary internals, heap dumps, `onTrimMemory`, LMK |
| 45 | 📝 | **Startup and runtime performance** | Baseline Profiles, Macrobenchmark, Perfetto |
| 46 | 📝 | **App size** | R8/ProGuard, resource shrinking, App Bundles, dynamic delivery |
| 47 | 📝 | **Security** | Keystore, encryption, certificate pinning, network security config |
| 48 | 📝 | **Permissions and privacy** | Runtime permissions, scoped storage, photo picker, API-level changes |
| 49 | 🔁 | **Review + mock interview #7** | Days 43–48 |
| 50 | 📝 | **NDK and JNI** | Native basics, JNI cost, when native is justified |

<a id="phase-6"></a>

## 🏗️ Phase 6 · Android system design

> **Goal:** run a senior system design interview end to end. Each day: requirements → high-level diagram → client architecture → data flow → caching and offline → trade-offs → **you present, I interview**.

| Day | Status | Design problem | Key challenges |
|:---:|:---:|---|---|
| 51 | 📝 | **The mobile system design framework** | Driving 45 minutes, requirement gathering, diagrams |
| 52 | 🏗️ | **Image loading library** | Memory/disk cache, request lifecycle, decoding |
| 53 | 🏗️ | **News feed (Instagram/Twitter style)** | Pagination, prefetch, offline, ranking updates |
| 54 | 🏗️ | **Chat app (WhatsApp style)** | Real-time transport, delivery states, sync, encryption |
| 55 | 🏗️ | **File downloader / media uploader** | Resumable transfers, WorkManager, progress, retries |
| 56 | 🔁 | **Mock system design interview** | Days 51–55 |
| 57 | 🏗️ | **Ride-hailing client (Uber style)** | Location updates, maps, battery, real-time tracking |
| 58 | 🏗️ | **Video streaming app** | ExoPlayer, adaptive bitrate, caching, DRM |
| 59 | 🏗️ | **Analytics SDK and feature flags** | Batching, persistence, sampling, remote config |
| 60 | 🏁 | **Final mock: full senior interview** | Coding + internals + system design |

---

<a id="sources"></a>

## 📚 Sources

This plan synthesizes, rather than copies, the best material available:

- 📘 [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions): topic coverage
- 📗 [developer.android.com](https://developer.android.com): official guides
- 🟣 [Kotlin docs](https://kotlinlang.org/docs/home.html) and the [coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html)
- 🔍 [AOSP source on cs.android.com](https://cs.android.com): internals
- 🏗️ [android/nowinandroid](https://github.com/android/nowinandroid): modern architecture reference
- 🗺️ [skydoves/android-developer-roadmap](https://github.com/skydoves/android-developer-roadmap)

<div align="center">

---

**One topic a day. Draw it, run it, break it, explain it.** 💚

</div>
