# iMoney

**A Kotlin Android finance app — MVVM/MVP, Retrofit, charts, payments, push, and i18n in one runnable reference app.**

**English** · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

[![Version](https://img.shields.io/badge/version-2.0.8-blue.svg)](https://github.com/xinpengfei520/iMoney/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84.svg?logo=android&logoColor=white)](https://github.com/xinpengfei520/iMoney)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF.svg?logo=kotlin&logoColor=white)](https://github.com/xinpengfei520/iMoney)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Download](https://img.shields.io/badge/Download-2.0.8-success.svg)](https://github.com/xinpengfei520/iMoney/releases/latest)

[![GitHub stars](https://img.shields.io/github/stars/xinpengfei520/iMoney.svg?style=social)](https://github.com/xinpengfei520/iMoney/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/xinpengfei520/iMoney.svg?style=social)](https://github.com/xinpengfei520/iMoney/network/members)
[![GitHub issues](https://img.shields.io/github/issues/xinpengfei520/iMoney.svg)](https://github.com/xinpengfei520/iMoney/issues)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/xinpengfei520/iMoney/pulls)

<p align="center">
  <img src="docs/images/architecture.webp" alt="iMoney architecture: UI layer, presentation layer, data and network layer, external services" width="100%" />
</p>

<p align="center">
  <sub>UI → presentation → Retrofit/OkHttp → the iMoney REST API and platform SDKs.</sub>
</p>

<p align="center">
  <a href="https://github.com/xinpengfei520/iMoney/releases/latest">
    <img src="https://img.shields.io/badge/Download_2.0.8-success?style=for-the-badge" alt="Download iMoney" />
  </a>
</p>

---

## Table of contents

- [Why this project](#why-this-project)
- [Features](#features)
- [Architecture](#architecture)
- [Requirements](#requirements)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Usage](#usage)
- [API reference](#api-reference)
- [Project structure](#project-structure)
- [Compatibility and known limitations](#compatibility-and-known-limitations)
- [FAQ](#faq)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Star History](#star-history)

## Why this project

iMoney has been an open-source Android finance project since 2016. The 2.x line rebuilt it in Kotlin, moved every screen to ViewBinding, and added an MVVM base alongside the original MVP contracts. What remains is a compact but complete app: a four-tab finance dashboard, product lists, charts, login and a nine-dot gesture lock, Alipay integration, push notifications, analytics, and in-app updates.

It is a learning and reference project, not a production banking product. Every layer lives in a single `app` module, so you can follow a request from a Fragment through a ViewModel or Presenter down to OkHttp and back, then run the same code on a device with one Gradle command.

## Features

- ✅ **Kotlin-first codebase** — all 110 files under `app/src/main/java` are Kotlin; the 2.0.0 release completed the Java-to-Kotlin migration.
- ✅ **Four-tab finance dashboard** — Home, Invest, Assets, and More, switched with `RadioGroup` + `FragmentManager` show/hide; the Invest tab uses `ViewPager2` + `TabLayout` with click-to-switch.
- ✅ **MVP and MVVM together** — contract-based MVP (`IView` / `IPresenter` / `IModel`) and `ViewModel` + `LiveData` base activities share the same app.
- ✅ **ViewBinding everywhere** — Activities, Fragments, Adapters, and custom widgets inflate generated binding classes instead of calling `findViewById`.
- ✅ **Retrofit + OkHttp networking** — one `ApiService` with dynamic `@Url` calls, a singleton `RetrofitClient`, FastJson parsing, and a build-time API host.
- ✅ **Charts** — bar, line, and pie chart screens built on MPAndroidChart.
- ✅ **Login and gesture lock** — phone + verification-code login, MD5 password hashing (legacy demo code), and a nine-dot pattern lock for app entry.
- ✅ **Payments, push, and growth SDKs** — Alipay SDK jars, JPush, Bugly crash reporting, GrowingIO analytics, and Pgyer in-app updates.
- ✅ **Internationalization and screen adaptation** — Chinese default, English and Traditional Chinese resources, an in-app language switcher, and `values-swXXXdp` dimension sets.
- ✅ **Debug-only tooling** — LeakCanary and UETool ship in debug builds and are replaced with no-op artifacts in release.

## Architecture

```mermaid
graph TB
    subgraph UI["UI layer"]
        Main["MainActivity<br/>Home · Invest · Assets · More"]
        Screens["Guide · Login · User info<br/>Gesture lock · Chart demos"]
    end
    subgraph Presentation["Presentation layer"]
        VM["ViewModel + LiveData"]
        MVP["MVP contract<br/>IView · IPresenter · IModel"]
    end
    subgraph Data["Data layer"]
        Api["ApiService<br/>Retrofit + OkHttp + FastJson"]
        Prefs["SpUtil<br/>SharedPreferences"]
    end
    subgraph Services["External services"]
        Backend["iMoney REST API<br/>api.vance.xin"]
        SDKs["Alipay · JPush · Bugly<br/>GrowingIO · MobSMS · Pgyer"]
    end
    UI --> Presentation
    Presentation --> Data
    Data --> Backend
    Presentation --> SDKs
    Data --> Prefs
```

- **UI layer** — `MainActivity` hosts `HomeFragment2`, `InvestFragment`, `MeFragment`, and `MoreFragment`; standalone activities cover the guide, login, user info, gesture lock, and chart demos.
- **Presentation layer** — legacy screens use `MvpBaseActivity` + `MvpBasePresenter` and a contract package; newer screens use `BaseVmActivity` + `ViewModel` + `LiveData`.
- **Data layer** — `RetrofitClient` builds a single OkHttp client (10 s connect/read/write timeouts), `ApiService` declares `@GET`/`@POST` methods with `@Url`, and responses return as `ResponseBody` for FastJson parsing. `SpUtil` wraps SharedPreferences for session, language, and gesture state.
- **External services** — `BuildConfig.HOST` is injected at build time; Alipay, JPush, Bugly, GrowingIO, MobSMSSDK, and Pgyer are initialized from `App`.

A typical request starts in a Fragment, is triggered by a ViewModel or Presenter, goes through `ApiService` and OkHttp, and comes back as JSON for the UI. The original module notes are in [project_dev.md](project_dev.md) (Chinese).

## Requirements

| Item | Requirement |
| --- | --- |
| Platform | Android 7.0 (API 24) or newer |
| SDK levels | `minSdk` 24 · `targetSdk` 34 · `compileSdk` 36 |
| Build runtime | JDK 17 |
| Build tooling | Gradle 9.5.1 (wrapper) · Android Gradle Plugin 9.2.1 · Kotlin 2.2.10 |
| ABIs | `arm64-v8a` and `armeabi-v7a` only |
| IDE | Android Studio (latest stable) |

## Installation

### Option 1: Install the prebuilt release

Every `v*` tag builds a signed APK in GitHub Actions and attaches it to the release. Download the latest one from [GitHub Releases](https://github.com/xinpengfei520/iMoney/releases/latest), allow installation from unknown sources on the device, and open the APK. Android 7.0 or newer is required.

> Release APKs are signed by CI from the keystore stored in repository secrets. Signing material is not committed to the repository.

### Option 2: Build from source

```bash
git clone https://github.com/xinpengfei520/iMoney.git
cd iMoney
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`. For a release build:

```bash
./gradlew assembleRelease
```

The output is named `iMoney_android_V2.0.8_<versionCode>_<yyyy-MM-dd>.apk`, where `versionCode` is computed from `git rev-list HEAD --count`. The Gradle wrapper downloads Gradle 9.5.1 on first use; JDK 17 must already be installed.

### Release signing

Release builds read their signing configuration from a git-ignored `keystore.properties` in the project root:

```properties
storeFile=/absolute/path/to/release.jks
storePassword=your-store-password
keyAlias=your-key-alias
keyPassword=your-key-password
```

Keep this file private and never commit it. Without it, `assembleRelease` produces an unsigned APK. CI recreates the file from the `KEYSTORE_BASE64`, `KEYSTORE_STORE_PASSWORD`, `KEYSTORE_KEY_ALIAS`, and `KEYSTORE_KEY_PASSWORD` repository secrets; the alias defaults to `android` and the key password defaults to the store password when those secrets are omitted.

## Quick start

```bash
# Build and install the debug APK on a connected device
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk

# Or use the bundled tasks: build release, install it, and launch MainActivity
./gradlew assembleRelease
./gradlew :app:installApk
./gradlew :app:launchApp
```

`:app:launchApp` runs `adb shell am start com.xpf.p2p/.MainActivity`. `:app:installApk` installs the **release** APK, so run `assembleRelease` first. Release builds need a signing configuration; see [Release signing](#release-signing).

### Choosing an API environment

The API host is compiled into `BuildConfig.HOST`. Both debug and release currently read `app/src/main/env/pro/config.properties` (`https://api.vance.xin`). To target another environment, change the `getHOST("pro")` argument in `app/build.gradle.kts` to `dev` or `test`; the matching file lives under `app/src/main/env/dev/` or `app/src/main/env/test/`.

## Usage

1. **First launch** — the guide pages (`GuideActivity`) appear once, then the app moves on to login and the main screen.
2. **Main dashboard** — four bottom tabs: Home (banner and product recommendations), Invest (全部理财 / 推荐理财 / 热门理财 tabs), Assets (opens a login prompt when signed out), and More.
3. **Login** — sign in with a phone number and verification code, or continue as a guest.
4. **Account security** — `AccountSafeActivity` can enable and reset a nine-dot gesture pattern; when the lock is enabled, `MeFragment` opens `GestureVerifyActivity` for verification.
5. **Charts** — `BarChartActivity`, `LineChartActivity`, and `PieChartActivity` are standalone MPAndroidChart demos.
6. **Language** — More → 多语言 opens `MultiLanguageActivity`; the choice is stored and applied on the next launch.
7. **Updates** — the More page shows the current version and links to this GitHub repository; release builds can also use the Pgyer update SDK.

<p align="center">
  <img src="screenshot/image1.png" alt="iMoney splash screen" width="24%" />
  <img src="screenshot/image2.png" alt="iMoney login screen" width="24%" />
  <img src="screenshot/image3.png" alt="iMoney home screen with product details" width="24%" />
</p>

<p align="center">
  <sub>Splash, login, and home screens. Captured from an earlier release (v1.4.5); the current build keeps the same flow and redesigns the More page.</sub>
</p>

## API reference

The client talks to the iMoney REST API through Retrofit. The full request/response contract, including the JWT envelope and static JSON routes, is documented in [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md) (Chinese, API v1.0.8).

| Purpose | Endpoint | Auth |
| --- | --- | --- |
| Login and issue a JWT | `POST /imoney/token/login` | Open |
| Legacy app login | `POST /imoney/login` | Open |
| Register a customer | `POST /imoney/customer/add` | Open |
| Read a user profile | `GET /imoney/user/{id}` | Bearer token |
| Read student data | `GET /imoney/student/all` | Bearer token |
| Static shopping / JSON data | `GET /imoney/{name}` | Open |

Client entry points:

| Type | Location |
| --- | --- |
| `ApiService` — Retrofit interface | `app/src/main/java/com/xpf/p2p/network/ApiService.kt` |
| `RetrofitClient` — OkHttp/Retrofit singleton | `app/src/main/java/com/xpf/p2p/network/RetrofitClient.kt` |
| Environment hosts | `app/src/main/env/{dev,test,pro}/config.properties` |
| Base URL | `https://api.vance.xin` |

## Project structure

```text
iMoney/
├── app/                         # The only application module
│   ├── libs/                    # Alipay, MobSMS, FastJson jars
│   ├── src/main/
│   │   ├── java/com/xpf/p2p/
│   │   │   ├── activity/        # Guide, login, user info, gesture, charts
│   │   │   ├── adapter/         # RecyclerView / ViewPager adapters
│   │   │   ├── base/            # BaseActivity, BaseFragment, MVP bases
│   │   │   ├── constants/       # API URLs, SharedPreferences keys, events
│   │   │   ├── entity/          # Product, User, gesture point models
│   │   │   ├── fragment/        # Home, Invest, Assets, More, product lists
│   │   │   ├── jpush/           # JPush receiver and helpers
│   │   │   ├── network/         # ApiService and RetrofitClient
│   │   │   ├── ui/              # MVVM login, main, and language modules
│   │   │   ├── utils/           # Locale, MD5, storage, crash, pay helpers
│   │   │   └── widget/          # Custom views and layouts
│   │   ├── res/                 # Layouts, drawables, values, swXXXdp dimens
│   │   ├── assets/              # Bundled OpenSans font
│   │   ├── jniLibs/             # JPush core (libjcore216.so) for both ABIs
│   │   └── env/                 # dev / test / pro host properties
│   └── build.gradle.kts
├── docs/api/                    # Backend API reference
├── docs/images/                 # README architecture image
├── screenshot/                  # App screenshots
├── gradle/libs.versions.toml    # Plugin and dependency versions
├── gradlew / gradlew.bat        # Gradle wrapper 9.5.1
└── .github/workflows/android.yml
```

## Compatibility and known limitations

| Area | Status |
| --- | --- |
| Android version | API 24–34 supported; `compileSdk` 36 |
| CPU architectures | `arm64-v8a` and `armeabi-v7a` only — x86/x86_64 emulators have no native libraries |
| Signing | Configured through a git-ignored `keystore.properties`; the old demo keystore was removed from the current tree but still exists in Git history — rotate it before shipping |
| Password handling | Passwords are hashed with MD5 in the legacy demo flow; use a modern password KDF before handling real accounts |
| More page | Notifications, security center, and About currently show placeholder toasts; language switching and the GitHub link are implemented |
| Backend data | The API reference notes that user queries still return a `password` field; clients should ignore it and must not use this stack with real user data |
| Environment selection | Only `pro` is wired into the default debug and release builds; `dev` and `test` require editing `getHOST(...)` |

## FAQ

<details>
<summary><b>Is iMoney a production banking app?</b></summary>

No. It is an open-source learning and reference project. The UI, sample accounts, API data, and demo signing configuration are intended for development and demonstration only.
</details>

<details>
<summary><b>Why can't I run it on an x86 emulator?</b></summary>

The project ships native libraries only for `arm64-v8a` and `armeabi-v7a`. Use an ARM system image, a physical device, or add the missing ABI artifacts yourself.
</details>

<details>
<summary><b>Where is the server code?</b></summary>

The companion Java web project is [xinpengfei520/iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb). The API contract for the currently deployed backend is in [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md).
</details>

<details>
<summary><b>How do I point the app at my own server?</b></summary>

Edit the host in `app/src/main/env/pro/config.properties`, or switch `getHOST("pro")` to `dev` / `test` in `app/build.gradle.kts` and edit that environment's file. Rebuild afterwards, because the host is compiled into `BuildConfig`.
</details>

<details>
<summary><b>Why is the version code not a round number?</b></summary>

`versionCode` is `git rev-list HEAD --count`, so it grows with every commit. CI checks out the full git history for the same reason.
</details>

## Roadmap

- [ ] Store application data in MySQL on the server side.
- [ ] Encrypt and verify data exchanged between the app and the server.
- [ ] Integrate Pgyer feedback.
- [ ] Add a tax calculator inspired by the Xiaomi calculator.
- [ ] Add bookkeeping features.
- [ ] Replace the placeholder entries on the More page with real screens.

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a branch: `git checkout -b feat/my-feature`.
3. Commit with [Conventional Commits](https://www.conventionalcommits.org/).
4. Open a [pull request](https://github.com/xinpengfei520/iMoney/pulls) and describe what you tested.

For bugs, open an [issue](https://github.com/xinpengfei520/iMoney/issues) with the device model, Android version, and a logcat excerpt.

## Author

**Vance** ([@xinpengfei520](https://github.com/xinpengfei520))

## License

```
Copyright (C) 2016 Vance

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

See [LICENSE](LICENSE) for the full text.

## Acknowledgements

- [eleme/UETool](https://github.com/eleme/UETool), [PhilJay/MPAndroidChart](https://github.com/PhilJay/MPAndroidChart), and [youth5201314/banner](https://github.com/youth5201314/banner) for the UI tooling.
- Bugly, GrowingIO, JPush, MobTech, and Pgyer for the platform SDKs.
- The companion server project [iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb).
- Everyone who reported issues and sent pull requests.

---

If this project helps you, please consider giving it a ⭐.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=xinpengfei520/iMoney&type=Date)](https://star-history.com/#xinpengfei520/iMoney&Date)
