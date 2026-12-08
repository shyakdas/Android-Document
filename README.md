<div align="center">

# 🤖 Android: Zero to Hero

**A simple, day-by-day plan to revise Android from the basics to Staff Engineer level.**

114 days · 90 minutes a day · 9 phases

</div>

---

## 👋 Start here

1. Go to the **next day** in the plan below (✅ means the lesson is written).
2. Study for **90 minutes**, in three blocks.
3. Answer the day's questions in the project chat. Your answers get reviewed before you move on.

### ⏱️ Your 90 minutes

| Block | Time | What to do |
|:---:|:---:|---|
| 1️⃣ | 25 min | **Understand** the idea: read the simple explanation and look at the diagram. |
| ☕ | 5 min | Break |
| 2️⃣ | 25 min | **See it in real life**: the real-world example and the deeper "how it works inside". |
| ☕ | 5 min | Break |
| 3️⃣ | 30 min | **Practise**: answer the questions and do the small build task. |

> 🔁 Every 7th day is a **review day**: no new topic, just recap, mixed questions and one coding problem.
> ⭐ marks a "build it yourself" task that top companies have asked in interviews.

---

## 🗺️ The plan at a glance

| # | Phase | Days | What you will learn |
|:---:|---|:---:|---|
| 1 | 🧱 [Android foundations](#phase-1) | 1–12 | How Android really runs your app: processes, components and the main thread. |
| 2 | 🟣 [Kotlin and coroutines](#phase-2) | 13–25 | Write Kotlin like an expert and understand coroutines and Flow from the inside. |
| 3 | 🎨 [UI: Views and Compose](#phase-3) | 26–38 | How every frame gets drawn, in both the old View system and Jetpack Compose. |
| 4 | 🏛️ [Architecture and data](#phase-4) | 39–52 | How to structure an app, and what libraries like Hilt, Retrofit and Room do for you. |
| 5 | 🧩 [Platform features](#phase-5) | 53–61 | The Android APIs real products use every day. |
| 6 | 🎬 [Media3 and ExoPlayer (your TiVo strength)](#phase-6) | 62–75 | Explain a video player end to end, from the stream URL to the pixels. |
| 7 | 🛡️ [Quality and engineering at scale](#phase-7) | 76–95 | Make apps fast, small, safe and stable, even with many teams working on them. |
| 8 | 🏗️ [System design (Staff level)](#phase-8) | 96–107 | Design whole apps in an interview: scope, numbers, API, architecture, trade-offs, rollout. |
| 9 | 🧭 [Staff leadership and interviews](#phase-9) | 108–114 | Prove Staff-level impact and pass the full interview loop. |

---

<a id="phase-1"></a>

## 🧱 Phase 1: Android foundations (Days 1–12)

*How Android really runs your app: processes, components and the main thread.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 1 | **[How Android starts your app](phase-1-foundations/day-01-platform-and-app-startup.md) ✅** | What happens from tapping the icon to the first screen | Measure your own app's start time |
| 2 | **Context** | What `Context` is, which one to use, and how it leaks memory | Find and fix 3 Context leaks |
| 3 | **Activity lifecycle and process death** | What happens when the user leaves, rotates, or Android kills your app | A form screen that survives process death |
| 4 | **Resources and configuration changes** | `values-*` folders, screen densities, dark mode, rotation | Handle a config change without losing state |
| 5 | **Fragments** | Fragment lifecycle vs its view lifecycle, back stack | Pass results between fragments |
| 6 | **Intents and deep links** | How Android finds the right screen, PendingIntent, App Links | A deep-link router |
| 7 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 8 | **Services** | Background and foreground services, and the newer Android limits | A foreground service with the right type |
| 9 | **Broadcasts and ContentProviders** | System events, sharing data, why providers run before your app | A small ContentProvider |
| 10 | **The main thread: Looper and Handler** | How the UI thread processes work, and what causes ANRs | ⭐ Build your own Looper + Handler |
| 11 | **Binder: how apps talk to the system** | How calls cross from your app into Android's system process | Two apps talking through AIDL |
| 12 | **Debugging toolkit** | adb, Layout/Database/Network Inspector, profilers, StrictMode | Debug a slow screen with the profilers |

[⬆ Back to top](#-start-here)

<a id="phase-2"></a>

## 🟣 Phase 2: Kotlin and coroutines (Days 13–25)

*Write Kotlin like an expert and understand coroutines and Flow from the inside.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 13 | **Kotlin features in depth** | inline, reified, sealed classes, value classes, delegation | Build a small Kotlin DSL |
| 14 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 15 | **Kotlin under the hood** | What your Kotlin code turns into (bytecode) | Read the bytecode of your own code |
| 16 | **Coroutines 1: how suspend works** | The hidden state machine behind every `suspend` function | Hand-write a suspend state machine |
| 17 | **Coroutines 2: structured concurrency** | Jobs, scopes, cancellation and error handling | Build your own Job with cancellation |
| 18 | **Coroutines 3: dispatchers and testing** | Threads behind coroutines, and testing with `runTest` | Build a test dispatcher |
| 19 | **Coroutines 4: channels and locks** | Channel, select, Mutex, Semaphore, producer/consumer | A rate limiter with coroutines |
| 20 | **Flow 1: the basics** | Cold flows, how `collect` works, `flowOn` | ⭐ Build your own Flow (asked at Google) |
| 21 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 22 | **Flow 2: operators and errors** | map, combine, zip, flatMapLatest, catch, retry, buffer | Search-as-you-type with Flow |
| 23 | **Flow 3: StateFlow and SharedFlow** | Hot flows, `stateIn`, collecting safely in UI | Build your own StateFlow |
| 24 | **Threads and memory model** | volatile, locks, atomics, garbage collection | A thread-safe LRU cache |
| 25 | **Generics and collections** | in/out variance, sequences vs lists | A type-safe event bus |

[⬆ Back to top](#-start-here)

<a id="phase-3"></a>

## 🎨 Phase 3: UI: Views and Compose (Days 26–38)

*How every frame gets drawn, in both the old View system and Jetpack Compose.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 26 | **How Views draw** | measure, layout, draw; invalidate vs requestLayout | A custom FlowLayout |
| 27 | **Touch events and RecyclerView** | How touches travel, how RecyclerView recycles views | A mini RecyclerView |
| 28 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 29 | **The rendering pipeline** | VSync, RenderThread, why frames drop (jank) | A frame-drop detector |
| 30 | **Compose 1: how recomposition works** | Composition, recomposition, the snapshot state system | Track recompositions on a screen |
| 31 | **Compose 2: state patterns** | State hoisting, remember, rememberSaveable, CompositionLocal | Refactor a screen to hoisted state |
| 32 | **Compose 3: stability and side effects** | Why Compose skips work, LaunchedEffect and friends | Fix unstable parameters on a screen |
| 33 | **Compose 4: layouts and performance** | Modifiers, custom layouts, lazy lists | A custom staggered grid |
| 34 | **Compose and Views together** | ComposeView, AndroidView, migrating screen by screen | Migrate one View screen to Compose |
| 35 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 36 | **Navigation and big screens** | Navigation, tablets, foldables | A back-stack navigator from scratch |
| 37 | **Theming and accessibility** | Material 3, TalkBack, edge-to-edge, languages | An accessible custom component |
| 38 | **Animations and graphics** | Animation APIs, shared elements, Canvas drawing | An animated Canvas widget |

[⬆ Back to top](#-start-here)

<a id="phase-4"></a>

## 🏛️ Phase 4: Architecture and data (Days 39–52)

*How to structure an app, and what libraries like Hilt, Retrofit and Room do for you.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 39 | **Architecture basics** | SOLID, MVVM vs MVI, one-way data flow | Clean up a messy Activity |
| 40 | **ViewModel and Lifecycle inside** | How ViewModel survives rotation, SavedStateHandle | Build your own ViewModelStore |
| 41 | **Dependency injection** | How Dagger/Hilt work, scopes, Koin compared | ⭐ Build your own DI container |
| 42 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 43 | **Design patterns in Android** | Builder, Factory, Observer, Adapter, Repository | ⭐ Build a mini RxJava |
| 44 | **Networking** | OkHttp, Retrofit inside, interceptors | A mini Retrofit |
| 45 | **Real-time networking** | WebSockets, server-sent events, GraphQL, gRPC | A live chat client with WebSockets |
| 46 | **Storage and Room** | Room, migrations, DataStore, files and MediaStore | A Room database with a migration |
| 47 | **Paging** | Paging 3: loading long lists page by page | A paged list from an API |
| 48 | **Offline-first and sync** | Work offline, sync later, resolve conflicts | An offline repository with a sync queue |
| 49 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 50 | **Background work** | WorkManager, Doze, battery limits | A retrying job scheduler |
| 51 | **Image loading** | How Glide/Coil cache and resize images | ⭐ Build your own image loader |
| 52 | **Modular apps** | Splitting an app into modules, and the rules between them | Split a small app into modules |

[⬆ Back to top](#-start-here)

<a id="phase-5"></a>

## 🧩 Phase 5: Platform features (Days 53–61)

*The Android APIs real products use every day.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 53 | **Notifications and push** | Channels, permissions, Firebase Cloud Messaging | A notification scheduler |
| 54 | **Widgets and shortcuts** | Home-screen widgets with Glance, app shortcuts | A Glance widget |
| 55 | **Location and sensors** | Getting location without draining the battery | A battery-friendly location tracker |
| 56 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 57 | **Bluetooth, NFC and Wi-Fi** | Talking to devices, BLE basics | A BLE scanner |
| 58 | **Camera** | CameraX vs Camera2, analysing frames | A CameraX analyser |
| 59 | **Sign-in and security keys** | Passkeys, Credential Manager, biometrics | A passkey sign-in flow |
| 60 | **Google Play features** | In-app purchases, updates, reviews, Play Integrity | A billing wrapper |
| 61 | **Other devices** | Wear OS, Android Auto, tablets, XR | One layout for phone, foldable and tablet |

[⬆ Back to top](#-start-here)

<a id="phase-6"></a>

## 🎬 Phase 6: Media3 and ExoPlayer (your TiVo strength) (Days 62–75)

*Explain a video player end to end, from the stream URL to the pixels.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 62 | **Media basics** | Containers vs codecs, MediaCodec, audio/video sync | Decode a video with MediaCodec |
| 63 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 64 | **The Player API** | ExoPlayer, player states, MediaItem, playlists | A playlist player |
| 65 | **Inside ExoPlayer** | The playback loop, renderers, buffering | A minimal player loop |
| 66 | **Sources and data loading** | MediaSource, DataSource, network stacks | A custom DataSource |
| 67 | **Streaming: HLS, DASH and live** | Manifests, live edge, low latency | An HLS playlist parser |
| 68 | **Choosing quality (ABR)** | How the player picks the right bitrate | ⭐ Build your own ABR algorithm |
| 69 | **DRM** | Widevine, licences, secure decoders | A licence request with retry |
| 70 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 71 | **Caching, downloads and preloading** | Offline downloads, preloading for short-video feeds | A disk cache + preloader |
| 72 | **Background playback and Cast** | MediaSession, notifications, Chromecast | A MediaSessionService |
| 73 | **Android TV** | D-pad focus, tunneled playback, HDR, live channels | A TV focus grid with a player |
| 74 | **Ads, analytics and debugging** | Ad insertion, playback quality metrics | A playback-quality tracker |
| 75 | **Player UI and editing** | Player controls in Compose, Transformer | Compose player controls |

[⬆ Back to top](#-start-here)

<a id="phase-7"></a>

## 🛡️ Phase 7: Quality and engineering at scale (Days 76–95)

*Make apps fast, small, safe and stable, even with many teams working on them.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 76 | **Testing 1: unit tests** | JUnit, MockK, Turbine, testing coroutines and Flow | Test a ViewModel with Flow |
| 77 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 78 | **Testing 2: UI and at scale** | Espresso, Compose tests, screenshots, flaky tests, Hilt testing | A UI test suite |
| 79 | **Memory and leaks** | Leaks, heap dumps, how LeakCanary works | ⭐ Build a mini LeakCanary |
| 80 | **App startup speed** | Baseline Profiles, Macrobenchmark, startup budgets | Speed up a cold start |
| 81 | **Smooth scrolling (jank)** | JankStats, Perfetto, monitoring real users | A jank dashboard |
| 82 | **Crashes and ANRs** | Crash handlers, ANR traces, Crashlytics, R8 mapping files | A crash reporter |
| 83 | **App size** | R8, shrinking, App Bundles | Measure and cut app size |
| 84 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 85 | **Security** | Keystore, encryption, certificate pinning | Encrypted storage |
| 86 | **Permissions and privacy** | Runtime permissions, photo picker, privacy rules | A clean permission flow |
| 87 | **Native code (NDK)** | JNI, when native code is worth it | A JNI bridge |
| 88 | **Kotlin Multiplatform** | Sharing code with iOS, trade-offs | A shared KMP module |
| 89 | **Gradle and build speed** | How Gradle works, caching, convention plugins | A convention plugin |
| 90 | **Lint and code quality** | Android Lint, Detekt, ktlint, custom rules | A custom lint rule |
| 91 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 92 | **CI/CD** | Pipelines, tests on devices, release automation | A full CI pipeline |
| 93 | **Feature flags and rollouts** | Remote config, A/B tests, staged rollouts, kill switches | A feature-flag system |
| 94 | **Accessibility and languages at scale** | Automated checks, RTL, translations | A11y checks in CI |
| 95 | **On-device AI** | Gemini Nano, ML Kit, on-device vs cloud | An ML Kit feature |

[⬆ Back to top](#-start-here)

<a id="phase-8"></a>

## 🏗️ Phase 8: System design (Staff level) (Days 96–107)

*Design whole apps in an interview: scope, numbers, API, architecture, trade-offs, rollout.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 96 | **How to answer a design question** | A 7-step framework for a 45-minute round | Your own design template |
| 97 | **Design an image loading library** | Caches, memory limits, an API other teams use | Design doc |
| 98 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 99 | **Design a news feed** | Pagination, prefetching, offline, updates | Design doc |
| 100 | **Design a chat app** | Real-time messages, delivery ticks, encryption, multi-device | Design doc |
| 101 | **Design a TV streaming app** | Live TV, VOD, DVR, DRM, downloads | Design doc |
| 102 | **Design an offline sync engine** | Edits offline, conflicts, migrations | Design doc |
| 103 | **Design a short-video feed** | Preloading, player pooling, data budgets | Design doc |
| 104 | **Design a ride-hailing app** | Live location, maps, battery, payments | Design doc |
| 105 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 106 | **Design a platform for 50 teams** | Modules, builds, flags, analytics, ownership | Design doc |
| 107 | **Design an app-monitoring system** | Crashes, ANRs, performance, alerts | Design doc |

[⬆ Back to top](#-start-here)

<a id="phase-9"></a>

## 🧭 Phase 9: Staff leadership and interviews (Days 108–114)

*Prove Staff-level impact and pass the full interview loop.*

| Day | Topic | In simple words | 🛠️ Build task |
|:---:|---|---|---|
| 108 | **What "Staff" means** | What Google, Microsoft, Netflix and Uber look for | Map your experience to each company |
| 109 | **Your story bank** | 10 STAR stories from your 12 years, including TiVo | Written story bank |
| 110 | **Leading without authority** | Design docs, tech strategy, tech debt, saying no | Write an RFC for a past decision |
| 111 | **Big migrations** | Java→Kotlin, Views→Compose, ExoPlayer→Media3 | A migration plan |
| 112 | 🔁 **Review day** | Recap the week, answer mixed questions, solve one coding problem | Mock interview |
| 113 | **Incidents, mentoring and hiring** | Running incidents, growing people, raising the bar | A postmortem + mentoring story |
| 114 | **Final full mock interview** | Coding + Android + design + behavioral | Full mock loop |

[⬆ Back to top](#-start-here)

---

## 📂 Where things are

- `phase-1-foundations/`: the written lessons for Phase 1 (more folders get added as lessons are written)
- `phase-1-foundations/notes/`: simple teacher-style notes with diagrams
- `labs/`: your build-task code (create it when you start the first lab)

## 📚 Sources

Built from the official [Android developer docs](https://developer.android.com/develop), [Media3 docs](https://developer.android.com/media/media3), [Kotlin docs](https://kotlinlang.org/docs/home.html), [AOSP source](https://cs.android.com), [Now in Android](https://github.com/android/nowinandroid) and [amitshekhariitbhu/android-interview-questions](https://github.com/amitshekhariitbhu/android-interview-questions).

<div align="center">

**One topic a day. Understand it, see it, build it.** 💚

</div>
