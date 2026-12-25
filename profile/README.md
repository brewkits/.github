<div align="center">

<img src="https://raw.githubusercontent.com/brewkits/.github/main/assets/brewkits-banner-dark.png" alt="BrewKits — Mobile Infrastructure & Vision Engines" width="100%" />

<br />

# BrewKits

**Production-grade infrastructure for Kotlin Multiplatform & Flutter, zero-copy camera pipelines, and the LAM film camera app.**

[![Website](https://img.shields.io/badge/brewkits.dev-Website-111827?style=flat-square)](https://brewkits.dev)
[![Libraries](https://img.shields.io/badge/Catalog-Open--Source_Libraries-4F46E5?style=flat-square)](https://brewkits.dev/libraries)
[![Kotlin Multiplatform](https://img.shields.io/badge/Kotlin_Multiplatform-2.1%2B-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org/docs/multiplatform.html)
[![Flutter](https://img.shields.io/badge/Flutter-3.10%2B-02569B?style=flat-square&logo=flutter&logoColor=white)](https://flutter.dev)
[![LAM Film Camera](https://img.shields.io/badge/Product-LAM_Film_Camera-D97706?style=flat-square)](https://brewkits.dev/lam/)

[Website](https://brewkits.dev) &nbsp;·&nbsp; [Library Catalog](https://brewkits.dev/libraries) &nbsp;·&nbsp; [LAM Film Camera](https://brewkits.dev/lam/) &nbsp;·&nbsp; [Security Policy](https://brewkits.dev/security) &nbsp;·&nbsp; [Contact](mailto:datacenter111@gmail.com)

</div>

---

## Engineering Principles

We build mobile infrastructure around the failure modes that thin wrappers ignore: OS process death, background execution budgets, lifecycle blind spots, static privacy scanners, and CPU-to-GPU memory copies.

- **Deterministic Lifecycle & Concurrency** — ViewModel-first APIs with scoped locking, explicit drop/execution semantics, WeakReference registries, and process-death state restoration.
- **Zero-Overhead Native Execution** — Background workers execute directly on Android `WorkManager` / Kotlin coroutines and iOS `BGTaskScheduler` / Swift async without booting redundant runtime engines.
- **Verified in Commercial Production** — Every pattern ships inside commercial applications on the Apple App Store and Google Play.

---

## Open-Source Libraries & Starters

Published on **Maven Central** (`dev.brewkits`) and **pub.dev**. Current versions, target matrices, and installation snippets are maintained at [brewkits.dev/libraries](https://brewkits.dev/libraries).

### Kotlin Multiplatform

| Repository | Targets | Architectural Focus | License |
| :--- | :--- | :--- | :---: |
| [**kmpworkmanager**](https://github.com/brewkits/kmpworkmanager) | Android · iOS | Unified background scheduler over Android `WorkManager` & iOS `BGTaskScheduler` — one-off, periodic, exact, and step-persisted task chains with KSP codegen, zero-Ktor core, and optional Ktor 3 HTTP workers | Apache-2.0 |
| [**Grant**](https://github.com/brewkits/Grant) | Android · iOS · Web/Wasm · JVM | Logic-first permission management with zero Activity/Fragment bindings, process-death recovery, iOS `Info.plist` crash guard, opt-in iOS framework isolation (zero phantom plist keys), and Compose Material 3 dialogs | Apache-2.0 |
| [**KRelay**](https://github.com/brewkits/KRelay) | Android · iOS · Desktop JVM · Wasm | Type-safe UI event and native interop bridge (`StoreKit`, Biometrics, Navigation, Toasts) with a WeakReference registry, sticky priority queue, and scoped multi-module isolation | Apache-2.0 |
| [**kmp-enterprise-template**](https://github.com/brewkits/kmp-enterprise-template) | Android · iOS | Modular Compose Multiplatform starter architecture with enforced `api`/`impl` boundaries, MVI, hardened Ktor, SQLCipher, Keystore/Keychain biometric app lock, and chaos/X-ray diagnostics | Apache-2.0 |

### Flutter & Dart

| Repository | Targets | Architectural Focus | License |
| :--- | :--- | :--- | :---: |
| [**hyper_render**](https://github.com/brewkits/hyper_render) | Android · iOS · Web · Desktop | Single-`RenderObject` layout engine for HTML, Markdown, and Quill Delta — CSS `float`, flexbox, grid, CJK Ruby/furigana, crash-free selection, real-time AI/LLM token streaming, XSS-safe defaults, and 1-line `flutter_html` migration | MIT |
| [**native_workmanager**](https://github.com/brewkits/native_workmanager) | Android · iOS | Zero-Flutter-Engine background scheduler with 25+ native Kotlin & Swift workers (HTTP sync, resumable transfers, EXIF image ops, AES-256-GCM crypto, files) and SQLite-backed task chains | MIT |
| [**flutter_debounce_throttle**](https://github.com/brewkits/flutter_debounce_throttle) | Flutter · Pure Dart · Server | Lifecycle-safe debounce, throttle, Token Bucket rate limiting, and 4-mode async concurrency control with explicit `Executed`/`Dropped` results, Hooks & Riverpod packages, and Redis server support | MIT |

---

## Commercial SDK — KMP-VisionX

**KMP-VisionX** is BrewKits' proprietary camera and real-time computer vision engine for Kotlin Multiplatform. Its source is private and powers our commercial imaging applications.

- **`kmp-zerocopy` & `kmp-visionx`** — Direct hardware buffer bridging (`SurfaceTexture`, `HardwareBuffer`, `CVPixelBuffer`) into Vulkan/Metal shaders and Compose Multiplatform viewfinders without CPU `memcpy`.
- **Imaging & Vision Pipeline** — Manual sensor controls (ISO, shutter, focus peaking, zebras), real-time 3D LUT color grading, skin-tone segmentation, barcode/OCR/document scanning, and on-device ML inference.

Commercial licensing inquiries: [datacenter111@gmail.com](mailto:datacenter111@gmail.com).

---

## Flagship Product — LAM Film Camera

**LAM** is an analog film camera and darkroom application for iPhone and Android built on **KMP-VisionX**, localized across **28 languages**.

<p>
  <a href="https://apps.apple.com/app/id6773256954"><img src="https://img.shields.io/badge/App_Store-LAM_Film_Camera-111827?style=flat-square&logo=apple&logoColor=white" alt="LAM on the App Store" /></a>
  <a href="https://play.google.com/store/apps/details?id=dev.brewkits.lam"><img src="https://img.shields.io/badge/Google_Play-LAM_Film_Camera-166534?style=flat-square&logo=google-play&logoColor=white" alt="LAM on Google Play" /></a>
  <a href="https://brewkits.dev/lam/"><img src="https://img.shields.io/badge/Web_Simulator-brewkits.dev%2Flam-92400E?style=flat-square" alt="LAM Web Simulator" /></a>
</p>

---

## Contact & Security

- **General & Commercial Inquiries:** [datacenter111@gmail.com](mailto:datacenter111@gmail.com)
- **Vulnerability Disclosure:** Follow [brewkits.dev/security](https://brewkits.dev/security) — please report security issues privately rather than opening public GitHub issues.

<div align="center">
  <sub>&copy; 2026 BrewKits. Open-source repositories are individually licensed under Apache-2.0 or MIT.</sub>
</div>
