# 6. Networking, Native Integration, Testing & Profiling

## 6.1. Networking (`http` vs. `dio`) & Backend Communication

| Feature | `http` (Official Dart Package) | `dio` (Feature-Rich HTTP Client) |
| :--- | :--- | :--- |
| **Scope & Footprint** | Minimalist, lightweight wrapper around standard HTTP requests. | Full-featured networking client designed for production apps. |
| **Interceptors** | Not built-in (requires custom `BaseClient` subclassing). | First-class **`InterceptorsWrapper`** (`onRequest`, `onResponse`, `onError`) for auth headers, token refresh, and logging. |
| **Request Cancellation** | Not supported natively. | Built-in **`CancelToken`** to abort in-flight requests on screen dispose. |
| **Configuration & Timeouts** | Configured per request/client manually. | Global `BaseOptions` (`baseUrl`, `connectTimeout`, `receiveTimeout`, headers). |
| **Uploads & Progress** | Manual `MultipartRequest`, no built-in progress callbacks. | `FormData` + `onSendProgress` / `onReceiveProgress` out of the box. |

### Common Backend & Data Channels in Flutter
- **REST / GraphQL:** `dio` or `retrofit` (code-generated REST client), `graphql_flutter`.
- **Local SQL & Storage:** `sqflite`, `drift` (type-safe reactive SQLite), `shared_preferences` (lightweight key-value), `flutter_secure_storage` (Keychain/Keystore for tokens).
- **Firebase Suite:** `firebase_auth`, `cloud_firestore` (real-time NoSQL streams), `firebase_messaging` (FCM push notifications), `firebase_crashlytics`.
- **Real-Time WebSockets:** `web_socket_channel` (exposes a Dart `Stream` and `StreamSink`).
- **Structured Logging:** `logger` or `talker` (integrates nicely with `dio` interceptors and BLoC observers).

---

## 6.2. Native Permissions & Wrapping Native Libraries

### Where to Configure Native Permissions
- **Android:**
  - Declare static permissions in **`android/app/src/main/AndroidManifest.xml`** inside `<manifest>` (above `<application>`), e.g.:
    ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    ```
  - Adjust SDK levels (`minSdk`, `targetSdk`) in `android/app/build.gradle` (or `.gradle.kts`).
- **iOS:**
  - Declare privacy usage descriptions in **`ios/Runner/Info.plist`** (required by App Store review for camera, location, photos, etc., e.g. `NSCameraUsageDescription`), plus `NSAppTransportSecurity` if configuring HTTP exceptions.
  - Manage iOS deployment target & native CocoaPods settings in `ios/Podfile`.
- **Runtime Requests:** Sensitive permissions (Camera, Location, Notifications) also require prompting the user at runtime via packages like `permission_handler`.

### Bridging & Wrapping Native Libraries (Android & iOS)
When no Dart package exists for a vendor SDK (Kotlin/Java on Android, Swift/Obj-C on iOS, or C/C++), expose it via Flutter's platform integration layers:

| Mechanism | Direction & Purpose |
| :--- | :--- |
| **`MethodChannel`** | Asynchronous request-response RPC calls between Dart and Kotlin/Swift (e.g., invoke native SDK method and await result). |
| **`EventChannel`** | Native-to-Dart **event streams** (e.g., continuous battery, Bluetooth, or sensor updates). |
| **`BasicMessageChannel`** | Bidirectional passing of raw messages with custom codecs. |
| **`PlatformView`** | Embeds native `AndroidView` or `UiKitView` directly inside Flutter's widget tree (e.g., native Maps/WebView). |
| **`pigeon`** | Code generator that produces **type-safe** Dart, Kotlin, and Swift platform-channel interfaces, eliminating manual string keys. |
| **`dart:ffi`** | Direct synchronous interoperability with native **C / C++ / Rust** shared libraries without platform-channel serialization overhead. |

---

## 6.3. Testing Strategies (Unit, Widget, Integration + TDD, BDD, A/B Testing)

| Test Layer / Methodology | Tools & Scope | Execution Speed & Purpose |
| :--- | :--- | :--- |
| **Unit Test** | `flutter_test`, `mocktail`/`mockito`, `bloc_test` | Fastest (no UI); verifies business logic, repositories, parsers, and BLoC state transitions. |
| **Widget Test** | `testWidgets`, `WidgetTester` (`pump`, `pumpAndSettle`) | Fast (headless); verifies single widget/screen rendering, layout, and tap/input interactions. |
| **Integration Test** | `integration_test` package | Slowest (real device/emulator); verifies end-to-end user journeys across screens and plugins. |
| **TDD (Test-Driven Dev)** | *Red -> Green -> Refactor* cycle | Write failing test first, implement minimal passing code, then refactor safely. |
| **BDD (Behavior-Driven Dev)** | `Given / When / Then` specs (`gherkin`, `bdd_widget_test`) | Aligns PM, QA, and devs around human-readable acceptance scenarios. |
| **A/B Testing** | Firebase Remote Config + Firebase Analytics | Serves variant A vs. B to segmented users in production and measures conversion/retention metrics. |

---

## 6.4. Package Management & Store Publishing

### `pubspec.yaml` vs. `pubspec.lock`
- **`pubspec.yaml`:** Declares app metadata, Dart/Flutter SDK constraints, `dependencies`, `dev_dependencies`, assets, and fonts using semantic versioning (`^1.2.3`).
- **`pubspec.lock`:** Records exact resolved package versions. **Commit `pubspec.lock` for applications** to guarantee reproducible builds; **omit it for reusable packages/libraries** so consumers resolve compatible versions.

### Store Release Checklist
- **Android (Google Play):** Generate upload keystore + `android/key.properties` -> configure signing in `build.gradle` -> run `flutter build appbundle --release` (`.aab`) -> upload to Play Console (Internal/Closed Testing -> Production).
- **iOS (App Store):** Enroll in Apple Developer Program -> configure unique Bundle ID, Distribution Certificate & Provisioning Profile in Xcode -> run `flutter build ipa --release` (or Xcode Archive) -> upload to App Store Connect -> distribute via TestFlight & submit for App Review.

---

## 6.5. Performance Profiling & Optimization

> **Golden Rule:** Never benchmark performance in Debug mode (JIT + assertions). Always run **`flutter run --profile`** on a **real physical device** and open **Flutter DevTools**.

### What to Inspect in Flutter DevTools
- **Performance View (UI vs. Raster Threads):** Both threads must finish within the frame budget (**`< 16.6 ms`** for 60 fps, **`< 8.3 ms`** for 120 fps) to prevent dropped frames (jank).
  - *UI Thread slow?* Expensive `build()`, synchronous JSON parsing, or oversized widget rebuilds.
  - *Raster Thread slow?* Complex clipping (`ClipPath`/`saveLayer`), uncached shadows, or heavy custom shaders.
- **Widget Rebuild Stats:** Pinpoints widgets rebuilding excessively on every state change.
- **CPU Profiler & Memory View:** Identifies hot functions, retained objects, and leaks (unclosed `StreamSubscription`s or undisposed controllers).

### High-Impact Optimizations
1. Use **`const` constructors** wherever possible so Flutter short-circuits subtree rebuilds.
2. Push `setState()`, `BlocBuilder`, and `ValueListenableBuilder` **down to leaf widgets** instead of rebuilding whole pages.
3. Always use **`ListView.builder` / `SliverList`** for long lists (lazy viewport rendering).
4. Offload CPU-heavy parsing/computation to **`Isolate.run(...)`**.
5. Resize decoded images using `cacheWidth` / `cacheHeight` and isolate fast-changing animations with `RepaintBoundary`.

---

[‹ Previous: 5. State Management & Navigation](./05-State-Management-and-Navigation.md) | [← Back to My Flutter Handbook](./My%20Flutter%20Handbook.md)
