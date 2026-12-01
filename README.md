<div align="center">

# 🤖 Android: Zero to Hero

### A 95-day Staff Android Engineer roadmap: platform internals → Media3/ExoPlayer → Staff system design

![Days](https://img.shields.io/badge/days-95-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Daily](https://img.shields.io/badge/daily-90%20min-4285F4?style=for-the-badge&logo=clockify&logoColor=white)
![Phases](https://img.shields.io/badge/phases-9-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Level](https://img.shields.io/badge/level-staff-FF6F00?style=for-the-badge)

*Pitched at the Staff bar of Google, Microsoft, Netflix and Uber: every topic goes to the internals, most come with a build-it-yourself lab, and the plan ends with Staff system design and leadership rounds.*

</div>

---

## 📑 Contents

- [How to use this repo](#how-to-use)
- [Roadmap at a glance](#roadmap)
- [Phase 1 · Foundations](#phase-1)
- [Phase 2 · Kotlin and concurrency](#phase-2)
- [Phase 3 · UI: Views to Compose](#phase-3)
- [Phase 4 · Architecture, data and libraries](#phase-4)
- [Phase 5 · Platform features](#phase-5)
- [Phase 6 · Media3 and ExoPlayer deep track](#phase-6)
- [Phase 7 · Quality, performance, security and tooling](#phase-7)
- [Phase 8 · Staff-level Android system design](#phase-8)
- [Phase 9 · Staff leadership and the interview loop](#phase-9)
- [The Staff bar](#staff-bar)
- [Official docs coverage map](#coverage)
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
| 🔬 | 25 min | Work through the **deep dive**, with source open on [cs.android.com](https://cs.android.com) or [androidx/media](https://github.com/androidx/media). |
| ❓ | 20 min | Answer the **questions** in writing, then get them reviewed. |
| 🛠️ | extra | **Build it yourself** lab, on days that have one: implement it in `labs/` without looking at the real library first. |

### 📄 Every day file has the same shape

```
1. Why it matters        → one-line reason a senior engineer should care
2. Mental model diagram  → Mermaid, renders right here on GitHub
3. Simple example        → smallest code that shows the idea
4. Real-world example    → how it shows up in production apps
5. Deep dive             → framework internals, source classes, edge cases
6. Senior gotchas        → the bugs and trade-offs experience teaches
7. Questions for you     → warm-up · core · Staff
8. Build it yourself     → implement a mini version of the real thing
9. Further reading       → the official doc pages this day covers
```

> 🔁 **Every 7th day is a review and mock interview day**: mixed questions from the week, one small coding exercise, and a recap diagram.

### 🗂️ Folder layout

```
📁 phase-1-foundations/
   └── day-01-platform-and-app-startup.md
📁 phase-2-kotlin-concurrency/
📁 phase-3-ui/
📁 phase-4-architecture-data/
📁 phase-5-platform-features/
📁 phase-6-media3-exoplayer/
📁 phase-7-quality-performance-security/
📁 phase-8-system-design/
📁 phase-9-staff-leadership/
📁 labs/        ← build-it-yourself code
```

**Legend:** ⭐ known interview ask · ✅ written · 📝 coming next · 🔁 review day · 🏗️ system design · 🆕 added from the docs review

---

<a id="roadmap"></a>

## 🗺️ Roadmap at a glance

```mermaid
flowchart LR
    P1["Phase 1<br>Foundations<br>Days 1-10"]
    P2["Phase 2<br>Kotlin + Concurrency<br>Days 11-21"]
    P3["Phase 3<br>UI: Views to Compose<br>Days 22-31"]
    P4["Phase 4<br>Architecture + Data<br>Days 32-43"]
    P5["Phase 5<br>Platform features<br>Days 44-52"]
    P6["Phase 6<br>Media3 + ExoPlayer<br>Days 53-66"]
    P7["Phase 7<br>Quality + Tooling<br>Days 67-77"]
    P8["Phase 8<br>Staff System Design<br>Days 78-88"]
    P9["Phase 9<br>Staff Leadership<br>Days 89-95"]
    P1 --> P2 --> P3 --> P4
    P4 --> P5 --> P6 --> P7 --> P8 --> P9
    style P1 fill:#3DDC84,color:#000
    style P2 fill:#7F52FF,color:#fff
    style P3 fill:#4285F4,color:#fff
    style P4 fill:#F4B400,color:#000
    style P5 fill:#00897B,color:#fff
    style P6 fill:#C2185B,color:#fff
    style P7 fill:#DB4437,color:#fff
    style P8 fill:#FF6F00,color:#fff
    style P9 fill:#37474F,color:#fff
```

| Phase | Days | Focus | You come out able to… |
|:---:|:---:|---|---|---|
| 🧱 1 | 1–10 | Platform, components, threading, IPC | Draw app startup, the lifecycle and Binder from memory |
| 🟣 2 | 11–21 | Kotlin internals, coroutines, Flow, JVM | Explain the coroutine state machine and Flow operators under the hood |
| 🎨 3 | 22–31 | Rendering, Views, Compose internals, animation | Debug jank and unnecessary recomposition with confidence |
| 🏛️ 4 | 32–43 | Architecture, DI, networking, storage, Gradle | Justify architecture choices and build offline-first data layers |
| 🧩 5 | 44–52 | Notifications, widgets, location, BLE, camera, identity, Play, form factors | Cover every platform API family an interviewer can ask about |
| 🎬 6 | 53–66 | Media fundamentals, ExoPlayer internals, streaming, DRM, TV | Explain a production video player end to end, from manifest to pixels |
| 🛡️ 7 | 67–77 | Testing, memory, performance, size, security, KMP, AI, CI | Profile, optimize, harden and ship a production app |
| 🏗️ 8 | 78–88 | Staff mobile system design | Drive a 45-minute Staff design round with numbers, contracts and rollout |
| 🧭 9 | 89–95 | Leadership, behavioral, interview loops | Prove Staff-level impact and pass the full loop |

---

<a id="phase-1"></a>

## 🧱 Phase 1 · Foundations, deeper than you remember

> **Goal:** know what the framework is actually doing under every component you use daily.

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 01 | ✅ | [**Platform architecture and how an app process starts**](phase-1-foundations/day-01-platform-and-app-startup.md) | Zygote, ART, `ActivityThread`, cold/warm/hot start || Trace a cold start with `am start -W` + Perfetto |
| 02 | 📝 | **Application, Context and its family** | `ContextImpl`, `ContextWrapper`, which context when, leaks || Find and fix three `Context` leaks |
| 03 | 📝 | **Activity lifecycle, tasks and process death** | Back stack, launch modes, saved state, recreation || Process-death-proof form screen |
| 04 | 📝 | **Fragments** | Lifecycle vs view lifecycle, `FragmentManager`, result APIs || Fragment result + back stack demo |
| 05 | 📝 | **Intents, PendingIntent and deep links** | Intent resolution, mutability flags, App Links || Deep-link router with verified App Links |
| 06 | 📝 | **Services** | Started vs bound, foreground service types, Android 14+ rules || Typed foreground service |
| 07 | 🔁 | **Review + mock interview #1** | Days 1–6 | Kotlin DSA problem + mini design |
| 08 | 📝 | **BroadcastReceivers and ContentProviders** | Implicit broadcast limits, provider init order || Custom `ContentProvider` + App Startup initializer |
| 09 | 📝 | **Looper, Handler, MessageQueue, Choreographer** | Main thread, idle handlers, sync barriers, ANRs | Your own `Looper` + `Handler` + `MessageQueue` |
| 10 | 📝 | **Binder and IPC** | AIDL, Messenger, `ServiceManager`, oneway calls | AIDL service and client across two processes |

<a id="phase-2"></a>

## 🟣 Phase 2 · Kotlin and concurrency, mastered

> **Goal:** read Kotlin like bytecode and reason about coroutines without guessing.

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 11 | 📝 | **Kotlin language deep dive** | `inline`, `reified`, value classes, sealed types, delegation | Property delegate + type-safe builder DSL |
| 12 | 📝 | **Kotlin under the hood** | Lambdas, extensions, `object`, companion and null-safety in bytecode || Read the bytecode of your own Kotlin code |
| 13 | 📝 | **Coroutines 1: suspend and the state machine** | CPS transform, `Continuation`, suspension points | Hand-write the suspend state machine |
| 14 | 🔁 | **Review + mock interview #2** | Days 8–13 | Kotlin DSA problem + mini design |
| 15 | 📝 | **Coroutines 2: structured concurrency** | `Job` tree, scopes, cancellation, exception handling | Your own `Job` / `CoroutineScope` with cancellation |
| 16 | 📝 | **Coroutines 3: dispatchers and testing** | `withContext`, thread pools, `runTest`, test dispatchers | Your own dispatcher + test dispatcher |
| 17 | 📝 | **Flow 1: cold flows and operators** | `flowOn`, `buffer`, `conflate`, `collectLatest` | ⭐ **Your own `Flow`** with `map`, `filter`, `flowOn` (asked at Google) |
| 18 | 📝 | **Flow 2: hot flows** | `StateFlow`, `SharedFlow`, `stateIn`, `callbackFlow`, lifecycle collection | Your own `StateFlow` / `SharedFlow` |
| 19 | 📝 | **JVM essentials for Android** | JMM, `volatile`, locks, GC in ART, reference types | Thread-safe LRU cache + blocking queue |
| 20 | 📝 | **Generics, variance and collections** | `in`/`out`, star projection, sequences vs collections | Type-safe event bus using variance |
| 21 | 🔁 | **Review + mock interview #3** | Days 15–20 | Kotlin DSA problem + mini design |

<a id="phase-3"></a>

## 🎨 Phase 3 · UI from Views to Compose

> **Goal:** understand every frame from input event to pixels, in both UI toolkits.

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 22 | 📝 | **View system internals** | Measure, layout, draw; `invalidate` vs `requestLayout`; custom views | Custom `FlowLayout` ViewGroup |
| 23 | 📝 | **Touch dispatch and RecyclerView internals** | Event interception, nested scrolling, recycler pools, `DiffUtil` | Mini RecyclerView: view pool + diffing |
| 24 | 📝 | **The rendering pipeline** | VSync, RenderThread, SurfaceFlinger, hardware acceleration, jank | Frame-drop monitor on `Choreographer` |
| 25 | 📝 | **Compose 1: composition and state** | Recomposition, slot table, snapshot system | Mini snapshot state + recomposition tracker |
| 26 | 📝 | **Compose 2: stability and side effects** | `remember`, `derivedStateOf`, effects, strong skipping | Stability audit of a real screen |
| 27 | 📝 | **Compose 3: layout and performance** | Phases, modifier internals, custom layouts, lazy lists | Custom Compose `Layout` (staggered grid) |
| 28 | 🔁 | **Review + mock interview #4** | Days 22–27 | Kotlin DSA problem + mini design |
| 29 | 📝 | **Navigation and adaptive UI** | Navigation 3 / Compose / Fragment nav, window size classes, foldables | Back-stack navigator from scratch |
| 30 | 📝 | **Theming, accessibility and insets** | Material 3, TalkBack semantics, localization, edge-to-edge | Accessible custom component |
| 31 | 🆕 | **Animations and graphics** | Property animators, Compose animation APIs, shared elements, Canvas | Animated Canvas component |

<a id="phase-4"></a>

## 🏛️ Phase 4 · Architecture, data and libraries

> **Goal:** design the layers of a modern app and know what your libraries do for you.

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 32 | 📝 | **Architecture principles** | SOLID, clean architecture, MVC/MVP/MVVM/MVI, UDF | Refactor a God-Activity to UDF |
| 33 | 📝 | **ViewModel and Lifecycle internals** | `ViewModelStore`, `SavedStateHandle`, lifecycle owners | Your own `ViewModelStore` + factory |
| 34 | 📝 | **Dependency injection** | Dagger/Hilt components and scopes, codegen, Koin comparison | ⭐ **Your own DI container** (scopes, lazy, qualifiers) |
| 35 | 🔁 | **Review + mock interview #5** | Days 29–34 | Kotlin DSA problem + mini design |
| 36 | 📝 | **Design patterns in Android** | Builder, Factory, Observer, Adapter, Repository, Strategy | ⭐ **Mini RxJava**: `Observable`, `map`, `subscribeOn` / `observeOn` |
| 37 | 📝 | **Networking** | OkHttp interceptors and pooling, Retrofit internals, serialization, Cronet | Mini Retrofit: dynamic proxy + interceptor chain |
| 38 | 📝 | **Persistence and storage** | Room codegen, SQLite, DataStore, scoped storage, MediaStore | KSP processor that generates DAO-like code |
| 39 | 📝 | **Offline-first and paging** | Single source of truth, sync, conflicts, Paging 3 | Offline-first repository with sync queue |
| 40 | 📝 | **Background work** | WorkManager internals, constraints, Doze, standby buckets, alarms | Job scheduler: constraints, retries, backoff |
| 41 | 📝 | **Image loading** | Glide/Coil cache layers, bitmap memory, downsampling | ⭐ **Your own image loader** (memory + disk cache, cancellation) |
| 42 | 🔁 | **Review + mock interview #6** | Days 36–41 | Kotlin DSA problem + mini design |
| 43 | 📝 | **Modularization and Gradle** | Feature/core modules, convention plugins, KSP vs KAPT, build speed | Gradle convention plugin |

<a id="phase-5"></a>

## 🧩 Phase 5 · Platform features 🆕

> **Goal:** close the gaps found in the official docs review. These are the API families that rarely show up in interview repos but often show up in real products.

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 44 | 🆕 | **Notifications and push** | Channels, styles, `POST_NOTIFICATIONS`, FCM delivery and priority | Notification scheduler with channels |
| 45 | 🆕 | **Widgets, shortcuts and tiles** | Glance app widgets, `RemoteViews`, app shortcuts, Quick Settings tiles | Glance widget backed by real data |
| 46 | 🆕 | **Location and sensors** | Fused Location Provider, geofencing, background location, sensor batching | Battery-aware location tracker |
| 47 | 🆕 | **Connectivity** | Bluetooth / BLE GATT, NFC, Wi-Fi, Companion Device Manager, `ConnectivityManager` | BLE scanner + GATT client |
| 48 | 🆕 | **Camera** | CameraX use cases vs Camera2 sessions, image analysis, extensions | CameraX analyzer pipeline |
| 49 | 🔁 | **Review + mock interview #7** | Days 43–48 | Kotlin DSA problem + mini design |
| 50 | 🆕 | **Identity and auth** | Credential Manager, passkeys, Sign in with Google, BiometricPrompt | Passkey sign-in flow |
| 51 | 🆕 | **Google Play features** | Play Billing, in-app updates and review, Play Integrity, Play Feature/Asset Delivery | Billing client wrapper with state machine |
| 52 | 🆕 | **Form factors** | Wear OS, Android Auto / Automotive, large screens and desktop, XR overview | Adaptive layout for phone, foldable, tablet |

<a id="phase-6"></a>

## 🎬 Phase 6 · Media3 and ExoPlayer deep track 🆕

> **Goal:** turn your TiVo ExoPlayer experience into a crisp, internals-level story. Built from the [Media3 docs](https://developer.android.com/media/media3) and the [androidx/media](https://github.com/androidx/media) source.

```mermaid
flowchart LR
    MI["MediaItem"] --> MS["MediaSource<br>HLS / DASH / Progressive"]
    MS --> DS["DataSource<br>network + cache"]
    MS --> TS["TrackSelector<br>ABR"]
    TS --> R["Renderers<br>video / audio / text"]
    R --> MC["MediaCodec<br>secure decoder + DRM"]
    MC --> SV["Surface / Display"]
    LC["LoadControl<br>buffering"] -.-> MS
    SES["MediaSession"] -.-> P["Player API"]
    P -.-> MS
```

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 53 | 🆕 | **Media fundamentals** | Containers vs codecs, `MediaCodec`, `MediaExtractor`, A/V sync, `SurfaceView` vs `TextureView` | Decode a video with raw `MediaCodec` |
| 54 | 🆕 | **Media3 architecture and the Player API** | `Player` interface, `ExoPlayer`, states, `MediaItem`, playlists, listeners | Playlist player wrapper |
| 55 | 🆕 | **ExoPlayer internals** | Playback thread, `ExoPlayerImplInternal` work loop, renderers, `LoadControl`, clocks | Minimal player loop (renderer + clock) |
| 56 | 🔁 | **Review + mock interview #8** | Days 50–55 | Kotlin DSA problem + mini design |
| 57 | 🆕 | **MediaSource, DataSource and extractors** | Progressive vs adaptive sources, OkHttp/Cronet stacks, custom `DataSource` | Custom `DataSource` (auth, metrics) |
| 58 | 🆕 | **Adaptive streaming and live** | HLS vs DASH vs SmoothStreaming, manifests, live edge, low latency, CMCD | HLS master/media playlist parser |
| 59 | 🆕 | **Track selection and ABR** | `DefaultTrackSelector`, `BandwidthMeter`, adaptive track selection, audio/text tracks | ⭐ **Your own ABR algorithm** |
| 60 | 🆕 | **DRM** | Widevine L1/L3, `MediaDrm`, license flow, key rotation, offline licenses, secure decoders | DRM license callback with retry |
| 61 | 🆕 | **Caching, downloads and preloading** | `SimpleCache`, `CacheDataSource`, `DownloadService`, `PreloadManager` for short-form feeds | Disk LRU cache + feed preloader |
| 62 | 🆕 | **MediaSession, background playback and Cast** | `MediaSessionService`, `MediaController`, notifications, Assistant, Cast | `MediaSessionService` with custom commands |
| 63 | 🔁 | **Review + mock interview #9** | Days 57–62 | Kotlin DSA problem + mini design |
| 64 | 🆕 | **Android TV playback** | Compose for TV / Leanback, D-pad focus, tunneled playback, HDR, frame-rate matching, TIF / live channels | TV D-pad focus grid + player |
| 65 | 🆕 | **Ads, analytics and debugging** | IMA client-side vs server-side ad insertion, `AnalyticsListener`, QoE metrics, `EventLogger`, battery | QoE listener (startup time, rebuffer ratio) |
| 66 | 🆕 | **Media3 UI and Transformer** | `PlayerView` vs Compose player UI, Transformer editing, tone mapping | Compose player controls |

<a id="phase-7"></a>

## 🛡️ Phase 7 · Quality, performance, security and tooling

> **Goal:** ship apps that are fast, small, stable and safe, and prove it with data.

| Day | Status | Topic | Key ideas | 🛠️ Build it yourself |
|:---:|:---:|---|---|---|
| 67 | 📝 | **Testing** | Unit, integration, UI (Espresso, Compose), fakes vs mocks, screenshot tests | Fakes vs mocks test suite |
| 68 | 📝 | **Memory** | Leaks, LeakCanary internals, heap dumps, `onTrimMemory`, LMK | ⭐ **Mini LeakCanary** (`WeakReference` + `ReferenceQueue`) |
| 69 | 📝 | **Startup and runtime performance** | Baseline Profiles, Macrobenchmark, Perfetto, Android vitals | Startup tracer + Baseline Profile |
| 70 | 🔁 | **Review + mock interview #10** | Days 64–69 | Kotlin DSA problem + mini design |
| 71 | 📝 | **App size and R8** | R8 full mode, resource shrinking, App Bundles, dynamic delivery | R8 rules audit |
| 72 | 📝 | **Security** | Keystore, encryption, certificate pinning, network security config, tapjacking | Encrypted storage on Keystore |
| 73 | 📝 | **Permissions and privacy** | Runtime permissions, photo picker, Privacy Sandbox, API-level changes | Permission flow state machine |
| 74 | 📝 | **NDK and JNI** | Native basics, JNI cost, 16 KB page sizes, when native is justified | JNI bridge |
| 75 | 🆕 | **Kotlin Multiplatform and on-device AI** | KMP shared logic, Gemini Nano / ML Kit, AI features on device vs cloud | Shared KMP module |
| 76 | 🆕 | **CI/CD and release** | Build variants, signing, Play Console tracks, staged rollouts, crash and ANR triage | CI pipeline with quality gates |
| 77 | 🔁 | **Review + mock interview #11** | Days 71–76 | Kotlin DSA problem + mini design |

<a id="phase-8"></a>

## 🏗️ Phase 8 · Staff-level Android system design

> **Goal:** run a Staff system design round end to end, the way Google, Microsoft, Netflix and Uber grade it. Senior candidates design a client. **Staff candidates set scope, defend trade-offs with numbers, design the client-server contract, and plan rollout, observability and ownership across teams.**

```mermaid
flowchart LR
    A["1. Scope<br>users, features, NFRs"] --> B["2. Estimate<br>QPS, payloads, storage"]
    B --> C["3. API contract<br>REST / GraphQL / gRPC / push"]
    C --> D["4. Client architecture<br>layers, modules, data flow"]
    D --> E["5. Deep dives<br>cache, offline, sync, perf"]
    E --> F["6. Trade-offs<br>alternatives and why not"]
    F --> G["7. Operate<br>rollout, flags, metrics, on-call"]
```

| Day | Status | Design problem | Staff-level focus |
|:---:|:---:|---|---|
| 78 | 📝 | **The Staff system design framework** | Scoping ambiguity, NFRs, back-of-envelope math, API design, how Staff is graded vs Senior |
| 79 | 🏗️ | **Image loading library (as a shared SDK)** | Public API design, memory budgets per device tier, versioning for 30 consuming teams |
| 80 | 🏗️ | **News feed at scale (Instagram / X style)** | Cursor pagination, prefetch budget, ranking updates, cache invalidation, cost of data |
| 81 | 🏗️ | **Real-time chat (WhatsApp style)** | WebSocket vs FCM vs polling, ordering, delivery receipts, E2E encryption, multi-device sync |
| 82 | 🏗️ | **TV streaming platform (TiVo / Netflix style)** | Live + VOD + DVR, EPG, DRM, ABR, downloads, device fragmentation, QoE metrics |
| 83 | 🏗️ | **Offline-first sync engine (Docs / Keep style)** | Operation logs, conflict resolution, CRDT vs last-write-wins, schema migration |
| 84 | 🔁 | **Mock Staff system design #1** | Days 78–83, graded with a Staff rubric |
| 85 | 🏗️ | **Short-video feed (Reels / Shorts style)** | Player pooling, preloading, cache budgets, bandwidth vs engagement trade-offs |
| 86 | 🏗️ | **Ride-hailing client (Uber style)** | Real-time location, map rendering, battery, flaky networks, payments, safety |
| 87 | 🏗️ | **Mobile platform for 50 teams** | Modular monolith vs micro-apps, build at 1,000+ modules, feature flags, experimentation, analytics SDK, ownership |
| 88 | 🏁 | **Mock Staff system design #2** | A cold problem, 45 minutes, with hard follow-ups on scale and failure modes |

<a id="phase-9"></a>

## 🧭 Phase 9 · Staff leadership and the interview loop

> **Goal:** pass the rounds that decide the level. At Staff, the behavioral and "technical leadership" rounds weigh as much as coding.

| Day | Status | Topic | What you prepare |
|:---:|:---:|---|---|
| 89 | 📝 | **The Staff role and company loops** | What Staff means at Google, Microsoft, Netflix, Uber; loop formats; levelling signals |
| 90 | 📝 | **Behavioral story bank** | 10 STAR stories from your 12 years (TiVo ExoPlayer work included), mapped to leadership signals |
| 91 | 🔁 | **Mock behavioral round** | Conflict, failure, influence without authority, ambiguity |
| 92 | 📝 | **Technical strategy and design docs** | Writing RFCs, choosing between options, managing tech debt, saying no |
| 93 | 📝 | **Large migrations and cross-team architecture** | Java → Kotlin, Views → Compose, ExoPlayer v2 → Media3: planning, metrics, rollout |
| 94 | 📝 | **Reliability, incidents and raising the bar** | Crash/ANR incident leadership, release quality, mentoring, hiring |
| 95 | 🏁 | **Final full loop** | Coding + Android domain + Staff system design + behavioral, back to back |

<a id="staff-bar"></a>

## 🎯 The Staff bar: what changes in every day

| Round | Senior answer | Staff answer (what this plan trains) |
|---|---|---|
| **Coding (DSA)** | Solves the problem | Solves it cleanly in Kotlin, states complexity, tests edge cases unprompted. Each 🔁 review day includes one problem. |
| **Android domain** | Knows the API | Knows the internals, the failure modes and the history of why the API looks like this |
| **Build it yourself** | Uses `Flow`, Hilt, Glide | Can implement a working mini version live and explain the real library's choices (⭐ marks known interview asks) |
| **System design** | Draws a clean client | Drives scope, quantifies, designs the API contract, plans rollout, metrics and ownership |
| **Behavioral** | Describes what they did | Shows impact beyond their team: direction set, people grown, org-level problems solved |

Every day's **Questions for you** has three tiers: warm-up, core, and **Staff** (open-ended trade-off and leadership questions).

---

<a id="coverage"></a>

## 🔎 Official docs coverage map

Every top-level section of [developer.android.com](https://developer.android.com/develop) mapped to where it is taught. Each day's **Further reading** links the exact doc pages it covers.

| Docs section | Covered on days |
|---|---|
| App fundamentals (components, manifest, processes) | 1–10 |
| Kotlin, coroutines and Flow | 11–21 |
| UI: Views, Compose, navigation, animation, accessibility | 22–31 |
| App architecture and Jetpack libraries | 32–36, 39 |
| Connectivity: networking | 37 |
| Data and files | 38–39 |
| Background work | 40 |
| Build: Gradle, modularization | 43, 76 |
| Notifications, widgets, shortcuts | 44–45 |
| Sensors and location | 46 |
| Connectivity: Bluetooth, NFC, Wi-Fi, devices | 47 |
| Media: camera | 48 |
| Identity | 50 |
| Google Play (billing, updates, integrity, delivery) | 51, 71 |
| Wear OS, Cars, Large screens, XR | 52 |
| Media: Media3, ExoPlayer, session, Cast, Transformer | 53–66 |
| TV | 64, 83 |
| Testing | 67 |
| Performance and Android vitals | 68–69 |
| App quality, size | 71 |
| Security and privacy | 72–73 |
| NDK | 74 |
| Kotlin Multiplatform, AI | 75 |
| Games, Health Connect | Out of scope (say if you want a day for either) |

---

<a id="sources"></a>

## 📚 Sources

This plan synthesizes, rather than copies, the best material available:

- 📘 [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions): topic coverage
- 📗 [developer.android.com](https://developer.android.com/develop): official guides, section by section
- 🎬 [Media3 docs](https://developer.android.com/media/media3) and [androidx/media source](https://github.com/androidx/media)
- 🟣 [Kotlin docs](https://kotlinlang.org/docs/home.html) and the [coroutines guide](https://kotlinlang.org/docs/coroutines-guide.html)
- 🔍 [AOSP source on cs.android.com](https://cs.android.com): internals
- 🏗️ [android/nowinandroid](https://github.com/android/nowinandroid): modern architecture reference
- 🗺️ [skydoves/android-developer-roadmap](https://github.com/skydoves/android-developer-roadmap)

<div align="center">

---

**One topic a day. Draw it, build it, break it, explain it.** 💚

</div>

