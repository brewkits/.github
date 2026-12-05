<div align="center">

# BrewKits

**Libraries for Flutter and Kotlin Multiplatform, a commercial camera SDK, and the LAM film camera app.**

[Website](https://brewkits.dev) &nbsp;·&nbsp; [Libraries](https://brewkits.dev/libraries) &nbsp;·&nbsp; [LAM](https://brewkits.dev/lam/) &nbsp;·&nbsp; [Contact](mailto:datacenter111@gmail.com)

</div>

---

## Open-source libraries

Each library links to its source, license and package registry page. Versions are shown on the registry, not here.

| Repository | Platform | What it does | License |
| :--- | :--- | :--- | :--- |
| [**Grant**](https://github.com/brewkits/Grant) | Kotlin Multiplatform | Type-safe permission requests from a ViewModel; optional Compose dialogs on Android and iOS | Apache-2.0 |
| [**kmpworkmanager**](https://github.com/brewkits/kmpworkmanager) | Kotlin Multiplatform | Background task scheduling over Android WorkManager and iOS background tasks | Apache-2.0 |
| [**KRelay**](https://github.com/brewkits/KRelay) | Kotlin Multiplatform | Sends UI commands (toast, navigation, permission prompts) from shared ViewModels to the platform UI, buffered until the UI is ready | Apache-2.0 |
| [**native_workmanager**](https://github.com/brewkits/native_workmanager) | Flutter (Android, iOS) | Background tasks run by native Kotlin and Swift workers without starting the Flutter engine | MIT |
| [**flutter_debounce_throttle**](https://github.com/brewkits/flutter_debounce_throttle) | Flutter and Dart | Debounce, throttle, rate limiting and async concurrency control; includes the pure-Dart `dart_debounce_throttle` | MIT |
| [**hyper_render**](https://github.com/brewkits/hyper_render) | Flutter | HTML renderer on a single custom render object, with CSS float layout, text selection and CJK support | MIT |

Details, install commands and supported targets for each: [brewkits.dev/libraries](https://brewkits.dev/libraries).

## Commercial SDK: KMP-VisionX (not open source)

KMP-VisionX is a proprietary camera and vision SDK for Kotlin Multiplatform. Its source is **not public**; this section only introduces it. It powers the LAM app below.

Modules, as built in-house:

- **kmp-zerocopy** and **kmp-visionx**: zero-copy native frame buffers, a camera controller, frame analyzers and Compose previews for Android and iOS.
- **Feature modules** (several are beta): barcode, face, OCR, document scan, photo editing and filters, on-device ML runtime, and camera permission wrapper.
- **Biometric and identity modules** (beta): camera-based vitals and liveness / identity matching. These are not medical or certified identity products.

Interested in evaluating or licensing it for your app? Email [datacenter111@gmail.com](mailto:datacenter111@gmail.com) with your platform, use case and timeline. Licensing terms are agreed per project.

## LAM: film camera app

LAM is BrewKits' camera app for iPhone and Android, built on the SDK above.

[App Store](https://apps.apple.com/app/id6773256954) &nbsp;·&nbsp; [Google Play](https://play.google.com/store/apps/details?id=dev.brewkits.lam) &nbsp;·&nbsp; [Guides](https://brewkits.dev/lam/guides/)

## Contact and security

- General questions and licensing: [datacenter111@gmail.com](mailto:datacenter111@gmail.com)
- Security reports: see [brewkits.dev/security](https://brewkits.dev/security). Please do not open public issues for vulnerabilities.

<div align="center"><sub>&copy; 2026 BrewKits. Each open-source repository carries its own license.</sub></div>
