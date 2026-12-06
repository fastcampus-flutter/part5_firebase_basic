# CHANGELOG

## 2026-12-06

### 1. SDK 최신화
- **Flutter**: `3.50.1`
- **Dart**: `3.14.0` (`pubspec.yaml`의 `environment.sdk`를 `^3.14.0`으로 업데이트)
- 대상 프로젝트: `firebase_flutter_basic`, `fastcampus-flutter-firebase`

### 2. 주요 패키지 업데이트 내역

#### `firebase_flutter_basic`
| 패키지 | 기존 버전 | 변경 버전 |
| --- | --- | --- |
| `cupertino_icons` | `^1.0.8` | `^2.0.0` |
| `file_picker` | `^8.0.3` | `^13.4.1` |
| `firebase_core` | `^2.32.0` | `^5.2.0` |
| `firebase_auth` | `^4.20.0` | `^7.1.0` |
| `firebase_storage` | `^11.7.7` | `^14.1.0` |
| `cloud_firestore` | `^4.17.5` | `^7.2.0` |
| `firebase_database` | `^10.5.7` | `^13.1.0` |
| `flutter_lints` (dev) | `^4.0.0` | `^6.0.0` |

#### `fastcampus-flutter-firebase`
| 패키지 | 기존 버전 | 변경 버전 |
| --- | --- | --- |
| `cupertino_icons` | `^1.0.8` | `^2.0.0` |
| `go_router` | `^15.1.2` | `^18.1.5` |
| `file_picker` | `^10.1.9` | `^13.4.1` |
| `firebase_core` | `^3.13.1` | `^5.2.0` |
| `google_sign_in` | `^6.3.0` | `^7.2.0` |
| `firebase_auth` | `^5.5.4` | `^7.1.0` |
| `cloud_firestore` | `^5.6.8` | `^7.2.0` |
| `firebase_storage` | `^12.4.6` | `^14.1.0` |
| `firebase_database` | `^11.3.6` | `^13.1.0` |
| `firebase_crashlytics` | `^4.3.6` | `^6.1.0` |
| `firebase_analytics` | `^11.4.6` | `^13.1.0` |
| `firebase_remote_config` | `^5.4.4` | `^7.1.0` |
| `flutter_lints` (dev) | `^6.0.0` | `^6.0.0` (유지) |

### 3. 코드 마이그레이션 및 플랫폼 설정 업데이트

#### 코드 마이그레이션
- **`file_picker` 13.x 대응** (`firebase_flutter_basic/lib/main.dart`, `fastcampus-flutter-firebase/lib/firebase_storage/firebase_storage_page.dart`):
  - `FilePicker.platform.pickFiles()` / `FilePickerResult` 대신 `FilePicker.pickFile()` 및 `PlatformFile?` API로 마이그레이션
- **`google_sign_in` 7.x 대응** (`fastcampus-flutter-firebase/lib/firebase_auth/firebase_auth_page.dart`):
  - `GoogleSignIn().signIn()` 대신 `GoogleSignIn.instance.initialize()` 및 `GoogleSignIn.instance.authenticate()` 사용으로 변경
  - 동기식 `googleUser.authentication` 및 `idToken` 기반 `GoogleAuthProvider.credential(idToken: ...)` 적용
- **`firebase_flutter_basic/lib/firebase_options.dart` 템플릿 추가**:
  - 누락되어 있던 `DefaultFirebaseOptions` 템플릿 파일 추가 (실습 시 `flutterfire configure`로 본인 Firebase 프로젝트 설정으로 재생성 필요)
- **테스트 및 린트 정리**:
  - `fastcampus-flutter-firebase/test/widget_test.dart`의 `const MyApp()` -> `MyApp()` 수정
  - `dart fix --apply`를 통해 `use_super_parameters`, `unused_import`, `sort_child_properties_last`, `strict_top_level_inference`, `unnecessary_to_list_in_spreads`, `avoid_function_literals_in_foreach_calls`, `unused_catch_clause` 등 정리

#### 플랫폼 설정 업데이트 (Android / iOS)
- **Android** (`firebase_flutter_basic`, `fastcampus-flutter-firebase` 공통):
  - Gradle Wrapper `9.5.0`, AGP `9.3.1` (내장 Kotlin 지원으로 `kotlin-android` 플러그인 제거), `JavaVersion.VERSION_17` 및 `kotlin { compilerOptions { jvmTarget = JvmTarget.JVM_17 } }` 적용
  - `compileSdk = flutter.compileSdkVersion`, `targetSdk = flutter.targetSdkVersion`, `minSdk = flutter.minSdkVersion`, `ndkVersion = flutter.ndkVersion` 적용
  - `com.google.gms.google-services` `4.4.2`, `com.google.firebase.crashlytics` `3.0.3` 업데이트
  - `firebase_flutter_basic/android`의 기존 Groovy Gradle(`*.gradle`)을 Kotlin DSL(`*.gradle.kts`)로 마이그레이션
- **iOS** (`firebase_flutter_basic/ios/Podfile`, `fastcampus-flutter-firebase/ios/Podfile`):
  - 최신 Firebase iOS SDK 요구사항에 맞춰 `platform :ios, '15.0'`으로 업데이트

### 4. 정적 분석 결과
- `firebase_flutter_basic`: `flutter analyze` 기준 **0 errors** (warning 2, info 9)
- `fastcampus-flutter-firebase`: `flutter analyze` 기준 **0 errors** (warning 2, info 48)
