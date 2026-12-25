<div align="center">

<a href="https://brewkits.dev">
  <img src="https://raw.githubusercontent.com/brewkits/.github/main/assets/hero-brewkits.svg" alt="BrewKits — Industrial-Grade Mobile Infrastructure & Zero-Copy Vision Engines" width="100%" />
</a>

<br />

[![Website](https://img.shields.io/badge/brewkits.dev-Portal-111827?style=flat-square)](https://brewkits.dev)
[![Library Catalog](https://img.shields.io/badge/Catalog-Open--Source_Libraries-4F46E5?style=flat-square)](https://brewkits.dev/libraries)
[![LAM Film Camera](https://img.shields.io/badge/Flagship_App-LAM_Film_Camera-B45309?style=flat-square)](https://brewkits.dev/lam/)
[![License](https://img.shields.io/badge/Licenses-Apache_2.0_%7C_MIT-059669?style=flat-square)](https://brewkits.dev/about)
[![Security](https://img.shields.io/badge/Security-Disclosure_Policy-1F2937?style=flat-square)](https://brewkits.dev/security)

[Website](https://brewkits.dev) &nbsp;·&nbsp; [Library Catalog](https://brewkits.dev/libraries) &nbsp;·&nbsp; [LAM Film Camera](https://brewkits.dev/lam/) &nbsp;·&nbsp; [Engineering Blog](https://brewkits.dev/blog) &nbsp;·&nbsp; [Security](https://brewkits.dev/security) &nbsp;·&nbsp; [datacenter111@gmail.com](mailto:datacenter111@gmail.com)

</div>

---

## Engineering Philosophy

> *"Don't just wrap the platform. Own the memory and the lifecycle."*

BrewKits builds mobile infrastructure and imaging engines around the production failure modes that thin wrappers overlook: OS process termination, opportunistic background execution budgets, configuration-change blind spots, static privacy binary scanners, and redundant CPU-to-GPU buffer copies.

- **Zero-Copy Hardware Pipelines** — Direct native buffer routing (`HardwareBuffer`, `SurfaceTexture`, `CVPixelBuffer`) into Vulkan/Metal shaders and ML analyzers without CPU `memcpy` overhead.
- **Deterministic Lifecycle & Concurrency** — ViewModel-first APIs, scoped mutex locking, explicit `Executed` vs. `Dropped` contracts, `WeakReference` registries, and persisted step recovery across process death.
- **Proven in Commercial Production** — Every library and architectural pattern is validated on physical devices and shipped inside commercial applications on the App Store and Google Play.

---

## Open-Source Ecosystem

All packages are published under permissive licenses (`Apache-2.0` or `MIT`) on **Maven Central** (`dev.brewkits`) and **pub.dev**. Full target matrices and installation guides: **[brewkits.dev/libraries](https://brewkits.dev/libraries)**.

### Kotlin Multiplatform

| Project | Release | Targets | Architectural Essence |
| :--- | :---: | :--- | :--- |
| [**kmpworkmanager**](https://github.com/brewkits/kmpworkmanager) | [![Maven Central](https://img.shields.io/maven-central/v/dev.brewkits/kmpworkmanager?style=flat-square&label=&color=4F46E5)](https://central.sonatype.com/artifact/dev.brewkits/kmpworkmanager) | Android · iOS | Unified background job scheduler over Android `WorkManager` & iOS `BGTaskScheduler` — one-off, periodic, exact, and step-persisted task chains with KSP codegen, zero-Ktor core, and optional Ktor 3 HTTP workers |
| [**Grant**](https://github.com/brewkits/Grant) | [![Maven Central](https://img.shields.io/maven-central/v/dev.brewkits/grant-core?style=flat-square&label=&color=4F46E5)](https://central.sonatype.com/artifact/dev.brewkits/grant-core) | Android · iOS · JS · Wasm · JVM | ViewModel-first permission engine — zero Activity/Fragment bindings, Android process-death recovery, iOS `Info.plist` crash guard, opt-in per-permission iOS framework isolation (zero phantom plist keys), and Compose Material 3 dialogs |
| [**KRelay**](https://github.com/brewkits/KRelay) | [![Maven Central](https://img.shields.io/maven-central/v/dev.brewkits/krelay?style=flat-square&label=&color=4F46E5)](https://central.sonatype.com/artifact/dev.brewkits/krelay) | Android · iOS · JVM · WasmJs | Type-safe UI command & native interop bridge (`StoreKit`, Play Core, Biometrics, Navigation, Toasts) — `WeakReference` leak-free registry, rotation-safe sticky priority queue, and scoped multi-module isolation |
| [**kmp-enterprise-template**](https://github.com/brewkits/kmp-enterprise-template) | [![OpenSSF](https://img.shields.io/ossf-scorecard/github.com/brewkits/kmp-enterprise-template?style=flat-square&label=scorecard)](https://scorecard.dev/viewer/?uri=github.com/brewkits/kmp-enterprise-template) | Android · iOS | Modular Compose Multiplatform starter architecture — enforced `api`/`impl` module boundaries, Sequential MVI, hardened Ktor (token refresh, circuit breaker, cert pinning), SQLCipher, hardware-backed biometric app lock, and chaos/X-ray inspector |

### Flutter & Dart

| Project | Release | Targets | Architectural Essence |
| :--- | :---: | :--- | :--- |
| [**hyper_render**](https://github.com/brewkits/hyper_render) | [![pub.dev](https://img.shields.io/pub/v/hyper_render?style=flat-square&label=&color=02569B)](https://pub.dev/packages/hyper_render) | Android · iOS · Web · Desktop | Single-`RenderObject` layout engine for HTML, Markdown, and Quill Delta — CSS `float`, flexbox, grid, W3C tables, CJK Ruby/furigana, crash-free selection, real-time AI/LLM token streaming, XSS-safe defaults, and 1-line `flutter_html` migration |
| [**native_workmanager**](https://github.com/brewkits/native_workmanager) | [![pub.dev](https://img.shields.io/pub/v/native_workmanager?style=flat-square&label=&color=02569B)](https://pub.dev/packages/native_workmanager) | Android · iOS | Zero-Flutter-Engine background task scheduler — 25+ native Kotlin & Swift workers (resumable HTTP, EXIF image processing, AES-256-GCM crypto, PDF, files), TLS certificate pinning, and SQLite-backed task chains |
| [**flutter_debounce_throttle**](https://github.com/brewkits/flutter_debounce_throttle) | [![pub.dev](https://img.shields.io/pub/v/flutter_debounce_throttle?style=flat-square&label=&color=02569B)](https://pub.dev/packages/flutter_debounce_throttle) | Flutter · Pure Dart · Server | Lifecycle-safe debounce, throttle, Token Bucket rate limiting, batching, and 4-mode async concurrency control — explicit `Executed`/`Dropped` results, `flutter_hooks` & `riverpod` bindings, pure-Dart `dart_debounce_throttle`, and Redis distributed store |

---

## Commercial Vision SDK — KMP-VisionX

**KMP-VisionX** is BrewKits' proprietary camera and real-time computer vision engine for Kotlin Multiplatform. Its source is private and powers our commercial imaging products.

```text
┌──────────────────────────────────────────────────────────────────────────┐
│                       COMPOSE MULTIPLATFORM STUDIO                       │
│         Shared Tactile Controls  ·  Live Scopes  ·  Design Tokens        │
├──────────────────────────────────────────────────────────────────────────┤
│                   KMP-VISIONX & ZEROCOPY NATIVE BRIDGE                   │
│      Direct DMA Buffer Pointers  ·  Atomic Ref Counting  ·  0 Memcpy     │
├────────────────────────────────────┬─────────────────────────────────────┤
│           ANDROID ENGINE           │             APPLE ENGINE            │
│    Camera2 / HardwareBuffer / GPU  │    AVFoundation / CVPixelBuffer /   │
│         OpenGL ES & Vulkan         │            Metal Shaders            │
└────────────────────────────────────┴─────────────────────────────────────┘
```

- **Core Imaging Pipeline (`kmp-visionx` & `kmp-zerocopy`)** — Manual ISO, shutter speed, focus peaking, zebras, real-time 3D LUT color grading, halation, grain synthesis, and on-device skin-tone segmentation.
- **Vision & Document Modules** — Barcode scanning, OCR, document detection, photo darkroom grading, and on-device ML runtime integration.
- **Commercial Licensing:** [datacenter111@gmail.com](mailto:datacenter111@gmail.com).

---

## Commercial Flagship — LAM · Film Camera

**LAM** is an analog film camera and darkroom application for iPhone and Android built on **KMP-VisionX** — featuring **17 camera bodies**, **31 film stocks**, real-time **True Skin** color preservation, and full localization across **28 languages**.

<p>
  <a href="https://apps.apple.com/app/id6773256954"><img src="https://img.shields.io/badge/App_Store-LAM_Film_Camera-111827?style=flat-square&logo=apple&logoColor=white" alt="LAM on the App Store" /></a>
  <a href="https://play.google.com/store/apps/details?id=dev.brewkits.lam"><img src="https://img.shields.io/badge/Google_Play-LAM_Film_Camera-166534?style=flat-square&logo=google-play&logoColor=white" alt="LAM on Google Play" /></a>
  <a href="https://brewkits.dev/lam/"><img src="https://img.shields.io/badge/Interactive_Simulator-brewkits.dev%2Flam-B45309?style=flat-square" alt="LAM Interactive WebGL Film Simulator" /></a>
  <a href="https://brewkits.dev/lam/guides/"><img src="https://img.shields.io/badge/Field_Guides-brewkits.dev%2Flam%2Fguides-1F2937?style=flat-square" alt="LAM Film Photography Guides" /></a>
</p>

---

## Quality Gates & Security Governance

- **Binary & Supply-Chain Discipline** — Public Kotlin APIs are locked via explicit-API mode and Binary Compatibility Validator (`apiCheck` / `checkKotlinAbi`), scanned continuously with CodeQL, and accompanied by CycloneDX SBOM generation where applicable.
- **Evidence-Only Claims** — Performance figures and platform guarantees are published only alongside reproducible tests or hardware measurements.
- **Responsible Disclosure** — Report security vulnerabilities privately per **[brewkits.dev/security](https://brewkits.dev/security)** or via [datacenter111@gmail.com](mailto:datacenter111@gmail.com).

<div align="center">
  <sub>&copy; 2026 <b>BrewKits</b> &nbsp;·&nbsp; Crafted for deterministic, high-performance mobile engineering.</sub>
</div>
