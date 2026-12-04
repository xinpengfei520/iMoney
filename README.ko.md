# iMoney

**Kotlin Android 금융 앱 — MVVM/MVP, Retrofit, 차트, 결제, 푸시, 다국어를 하나의 실행 가능한 레퍼런스로.**

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **한국어**

[![Version](https://img.shields.io/badge/version-2.0.9-blue.svg)](https://github.com/xinpengfei520/iMoney/releases)
[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84.svg?logo=android&logoColor=white)](https://github.com/xinpengfei520/iMoney)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF.svg?logo=kotlin&logoColor=white)](https://github.com/xinpengfei520/iMoney)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Download](https://img.shields.io/badge/Download-2.0.9-success.svg)](https://github.com/xinpengfei520/iMoney/releases/latest)

[![GitHub stars](https://img.shields.io/github/stars/xinpengfei520/iMoney.svg?style=social)](https://github.com/xinpengfei520/iMoney/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/xinpengfei520/iMoney.svg?style=social)](https://github.com/xinpengfei520/iMoney/network/members)
[![GitHub issues](https://img.shields.io/github/issues/xinpengfei520/iMoney.svg)](https://github.com/xinpengfei520/iMoney/issues)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/xinpengfei520/iMoney/pulls)

<p align="center">
  <img src="docs/images/architecture.webp" alt="iMoney 아키텍처: UI 계층, 프레젠테이션 계층, 데이터 및 네트워크 계층, 외부 서비스" width="100%" />
</p>

<p align="center">
  <sub>UI → 프레젠테이션 계층 → Retrofit/OkHttp → iMoney REST API와 플랫폼 SDK.</sub>
</p>

<p align="center">
  <a href="https://github.com/xinpengfei520/iMoney/releases/latest">
    <img src="https://img.shields.io/badge/Download_2.0.9-success?style=for-the-badge" alt="iMoney 다운로드" />
  </a>
</p>

---

## 목차

- [이 프로젝트 소개](#이-프로젝트-소개)
- [기능](#기능)
- [아키텍처](#아키텍처)
- [요구 사항](#요구-사항)
- [설치](#설치)
- [빠른 시작](#빠른-시작)
- [사용 방법](#사용-방법)
- [API 레퍼런스](#api-레퍼런스)
- [프로젝트 구조](#프로젝트-구조)
- [호환성 및 알려진 제한](#호환성-및-알려진-제한)
- [FAQ](#faq)
- [로드맵](#로드맵)
- [기여하기](#기여하기)
- [작성자](#작성자)
- [라이선스](#라이선스)
- [감사의 글](#감사의-글)
- [Star History](#star-history)

## 이 프로젝트 소개

iMoney는 2016년부터 이어져 온 오픈소스 Android 금융 프로젝트입니다. 2.x 계열에서는 코드를 Kotlin으로 다시 작성하고 모든 화면을 ViewBinding으로 옮겼으며, 기존 MVP 계약과 함께 MVVM 기반을 추가했습니다. 그 결과 4탭 금융 대시보드, 상품 목록, 차트, 로그인과 9점 제스처 잠금, Alipay 연동, 푸시 알림, 분석 SDK, 앱 내 업데이트를 갖춘 작지만 완성도 있는 앱이 되었습니다.

학습 및 레퍼런스용 프로젝트이며 실제 운영 환경의 은행 앱이 아닙니다. 모든 계층이 하나의 `app` 모듈 안에 있어, Fragment에서 ViewModel 또는 Presenter를 거쳐 OkHttp로 이어지는 요청 흐름을 따라가고 같은 코드를 Gradle 명령 하나로 기기에 실행할 수 있습니다.

## 기능

- ✅ **Kotlin 우선 코드베이스** — `app/src/main/java` 아래 110개 파일이 모두 Kotlin입니다. 2.0.0 릴리스에서 Java에서 Kotlin으로의 마이그레이션을 완료했습니다.
- ✅ **4탭 금융 대시보드** — 홈, 투자, 자산, 더보기를 `RadioGroup` + `Fragment`로 구성하고 `FragmentManager`의 show/hide로 전환합니다. 투자 탭은 `ViewPager2` + `TabLayout`을 사용하며 탭을 눌러 전환할 수 있습니다.
- ✅ **MVP와 MVVM의 공존** — 계약 기반 MVP(`IView` / `IPresenter` / `IModel`)와 `ViewModel` + `LiveData` 기반 Activity가 같은 앱에 함께 있습니다.
- ✅ **전면적인 ViewBinding** — Activity, Fragment, Adapter, 커스텀 위젯이 생성된 Binding 클래스를 사용하며 `findViewById`를 호출하지 않습니다.
- ✅ **Retrofit + OkHttp 네트워크 계층** — 동적 `@Url`을 사용하는 단일 `ApiService`, 싱글턴 `RetrofitClient`, FastJson 파싱, 빌드 시점에 주입되는 API 호스트.
- ✅ **차트** — MPAndroidChart 기반의 막대, 선, 원형 차트 화면.
- ✅ **로그인과 제스처 잠금** — 휴대폰 번호 + 인증번호 로그인, MD5 비밀번호 해시(레거시 데모 코드), 앱 진입용 9점 패턴 잠금.
- ✅ **결제, 푸시, 그로스 SDK** — Alipay SDK jar, JPush, Bugly 크래시 리포팅, GrowingIO 분석, Pgyer 앱 내 업데이트.
- ✅ **다국어와 화면 적응** — 중국어 기본, 영어 및 번체 중국어 리소스, 앱 내 언어 전환, `values-swXXXdp` 치수 세트.
- ✅ **디버그 전용 도구** — LeakCanary와 UETool은 debug 빌드에만 포함되고 release에서는 no-op 아티팩트로 대체됩니다.

## 아키텍처

```mermaid
graph TB
    subgraph UI["UI 계층"]
        Main["MainActivity<br/>홈 · 투자 · 자산 · 더보기"]
        Screens["가이드 · 로그인 · 사용자 정보<br/>제스처 잠금 · 차트 예제"]
    end
    subgraph Presentation["프레젠테이션 계층"]
        VM["ViewModel + LiveData"]
        MVP["MVP 계약<br/>IView · IPresenter · IModel"]
    end
    subgraph Data["데이터 계층"]
        Api["ApiService<br/>Retrofit + OkHttp + FastJson"]
        Prefs["SpUtil<br/>SharedPreferences"]
    end
    subgraph Services["외부 서비스"]
        Backend["iMoney REST API<br/>api.vance.xin"]
        SDKs["Alipay · JPush · Bugly<br/>GrowingIO · MobSMS · Pgyer"]
    end
    UI --> Presentation
    Presentation --> Data
    Data --> Backend
    Presentation --> SDKs
    Data --> Prefs
```

- **UI 계층** — `MainActivity`가 `HomeFragment2`, `InvestFragment`, `MeFragment`, `MoreFragment`를 호스팅합니다. 가이드, 로그인, 사용자 정보, 제스처 잠금, 차트 예제는 별도 Activity입니다.
- **프레젠테이션 계층** — 기존 화면은 `MvpBaseActivity` + `MvpBasePresenter`와 계약 패키지를 사용하고, 최신 화면은 `BaseVmActivity` + `ViewModel` + `LiveData`를 사용합니다.
- **데이터 계층** — `RetrofitClient`가 단일 OkHttp 클라이언트(연결·읽기·쓰기 타임아웃 각 10초)를 만들고, `ApiService`가 `@Url`과 함께 `@GET`/`@POST`를 선언합니다. 응답은 `ResponseBody`로 돌아와 FastJson으로 파싱됩니다. `SpUtil`은 SharedPreferences를 감싸 세션, 언어, 제스처 상태를 저장합니다.
- **외부 서비스** — `BuildConfig.HOST`는 빌드 시점에 주입됩니다. Alipay, JPush, Bugly, GrowingIO, MobSMSSDK, Pgyer는 `App`에서 초기화됩니다.

일반적인 요청은 Fragment에서 시작해 ViewModel 또는 Presenter가 트리거하고, `ApiService`와 OkHttp를 거쳐 JSON으로 UI에 돌아옵니다. 원래 모듈 설명은 [project_dev.md](project_dev.md)(중국어)에 있습니다.

## 요구 사항

| 항목 | 요구 사항 |
| --- | --- |
| 플랫폼 | Android 7.0(API 24) 이상 |
| SDK 레벨 | `minSdk` 24 · `targetSdk` 34 · `compileSdk` 36 |
| 빌드 런타임 | JDK 17 |
| 빌드 도구 | Gradle 9.5.1(wrapper) · Android Gradle Plugin 9.2.1 · Kotlin 2.2.10 |
| ABI | `arm64-v8a`와 `armeabi-v7a`만 지원 |
| IDE | Android Studio(최신 안정판) |

## 설치

### 방법 1: 빌드된 버전 설치

`v*` 태그를 푸시할 때마다 GitHub Actions가 서명된 APK를 빌드해 Release에 첨부합니다. [GitHub Releases](https://github.com/xinpengfei520/iMoney/releases/latest)에서 최신 APK를 내려받고, 기기에서 "알 수 없는 출처의 앱 설치"를 허용한 뒤 엽니다. Android 7.0 이상이 필요합니다.

> Release APK는 저장소 Secrets에 저장된 키스토어로 CI가 서명합니다. 서명 자료는 저장소에 커밋되지 않습니다.

### 방법 2: 소스에서 빌드

```bash
git clone https://github.com/xinpengfei520/iMoney.git
cd iMoney
./gradlew assembleDebug
```

debug APK는 `app/build/outputs/apk/debug/app-debug.apk`에 생성됩니다. release 빌드는 다음과 같습니다.

```bash
./gradlew assembleRelease
```

출력 파일 이름은 `iMoney_android_V2.0.9_<versionCode>_<yyyy-MM-dd>.apk`이며, `versionCode`는 `git rev-list HEAD --count`로 계산됩니다. 첫 빌드 시 Gradle wrapper가 Gradle 9.5.1을 내려받으므로 JDK 17이 미리 설치되어 있어야 합니다.

### Release 서명 설정

Release 빌드는 프로젝트 루트의 Git 관리 대상이 아닌 `keystore.properties`에서 서명 설정을 읽습니다:

```properties
storeFile=/absolute/path/to/release.jks
storePassword=your-store-password
keyAlias=your-key-alias
keyPassword=your-key-password
```

이 파일은 비밀로 유지하고 절대 커밋하지 마세요. 파일이 없으면 `assembleRelease`는 서명되지 않은 APK를 생성합니다. CI는 `KEYSTORE_BASE64`, `KEYSTORE_STORE_PASSWORD`, `KEYSTORE_KEY_ALIAS`, `KEYSTORE_KEY_PASSWORD` Secrets로 이 파일을 다시 만듭니다. 별칭과 키 비밀번호를 생략하면 별칭은 `android`, 키 비밀번호는 스토어 비밀번호가 사용됩니다.

## 빠른 시작

```bash
# debug APK를 빌드하고 연결된 기기에 설치
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk

# 또는 내장 태스크로 release 빌드, 설치, MainActivity 실행
./gradlew assembleRelease
./gradlew :app:installApk
./gradlew :app:launchApp
```

`:app:launchApp`은 `adb shell am start com.xpf.p2p/.MainActivity`를 실행합니다. `:app:installApk`는 **release** APK를 설치하므로 먼저 `assembleRelease`를 실행해야 합니다. Release 빌드에는 서명 설정이 필요합니다. [Release 서명 설정](#release-서명-설정)을 참고하세요.

### API 환경 선택

API 호스트는 `BuildConfig.HOST`에 컴파일됩니다. 현재 debug와 release 모두 `app/src/main/env/pro/config.properties`(`https://api.vance.xin`)를 읽습니다. 다른 환경을 사용하려면 `app/build.gradle.kts`의 `getHOST("pro")`를 `dev` 또는 `test`로 바꾸고 `app/src/main/env/dev/` 또는 `app/src/main/env/test/`의 설정 파일을 수정하세요. 변경 후에는 다시 빌드해야 합니다.

## 사용 방법

1. **첫 실행** — 가이드 페이지(`GuideActivity`)가 한 번만 표시된 후 로그인 화면과 메인 화면으로 이동합니다.
2. **메인 화면** — 하단에 4개 탭이 있습니다. 홈(배너와 상품 추천), 투자(전체 / 추천 / 인기 탭), 자산(로그아웃 상태에서는 로그인 안내 표시), 더보기.
3. **로그인** — 휴대폰 번호와 인증번호로 로그인하거나 게스트로 체험합니다.
4. **계정 보안** — `AccountSafeActivity`에서 9점 제스처 패턴을 활성화하거나 재설정할 수 있습니다. 잠금이 활성화되면 `MeFragment`가 `GestureVerifyActivity`를 열어 검증합니다.
5. **차트** — `BarChartActivity`, `LineChartActivity`, `PieChartActivity`는 독립적인 MPAndroidChart 데모 화면입니다.
6. **언어** — 더보기 → 다국어에서 `MultiLanguageActivity`를 엽니다. 선택한 언어는 저장되어 다음 실행 시 적용됩니다.
7. **업데이트** — 더보기 페이지에 현재 버전과 이 GitHub 저장소 링크가 표시됩니다. release 빌드는 Pgyer 업데이트 SDK도 사용할 수 있습니다.

<p align="center">
  <img src="screenshot/image1.png" alt="iMoney 스플래시 화면" width="24%" />
  <img src="screenshot/image2.png" alt="iMoney 로그인 화면" width="24%" />
  <img src="screenshot/image3.png" alt="iMoney 홈 화면과 상품 상세" width="24%" />
</p>

<p align="center">
  <sub>스플래시, 로그인, 홈 화면. 이전 릴리스(v1.4.5)에서 캡처했으며, 현재 빌드는 같은 흐름을 유지하면서 더보기 페이지를 새로 디자인했습니다.</sub>
</p>

## API 레퍼런스

클라이언트는 Retrofit을 통해 iMoney REST API와 통신합니다. JWT 응답 형식과 정적 JSON 경로를 포함한 전체 요청/응답 계약은 [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md)(중국어, API v1.0.8)에 있습니다.

| 용도 | 엔드포인트 | 인증 |
| --- | --- | --- |
| 로그인 및 JWT 발급 | `POST /imoney/token/login` | 공개 |
| 레거시 앱 로그인 | `POST /imoney/login` | 공개 |
| 고객 등록 | `POST /imoney/customer/add` | 공개 |
| 사용자 정보 조회 | `GET /imoney/user/{id}` | Bearer token |
| 학생 데이터 조회 | `GET /imoney/student/all` | Bearer token |
| 정적 쇼핑 / JSON 데이터 | `GET /imoney/{name}` | 공개 |

클라이언트 진입점:

| 유형 | 위치 |
| --- | --- |
| `ApiService` — Retrofit 인터페이스 | `app/src/main/java/com/xpf/p2p/network/ApiService.kt` |
| `RetrofitClient` — OkHttp/Retrofit 싱글턴 | `app/src/main/java/com/xpf/p2p/network/RetrofitClient.kt` |
| 환경별 호스트 | `app/src/main/env/{dev,test,pro}/config.properties` |
| 기본 URL | `https://api.vance.xin` |

## 프로젝트 구조

```text
iMoney/
├── app/                         # 유일한 애플리케이션 모듈
│   ├── libs/                    # Alipay, MobSMS, FastJson jar
│   ├── src/main/
│   │   ├── java/com/xpf/p2p/
│   │   │   ├── activity/        # 가이드, 로그인, 사용자 정보, 제스처, 차트
│   │   │   ├── adapter/         # RecyclerView / ViewPager 어댑터
│   │   │   ├── base/            # BaseActivity, BaseFragment, MVP 기반
│   │   │   ├── constants/       # API URL, SharedPreferences 키, 이벤트
│   │   │   ├── entity/          # 상품, 사용자, 제스처 포인트 모델
│   │   │   ├── fragment/        # 홈, 투자, 자산, 더보기, 상품 목록
│   │   │   ├── jpush/           # JPush 리시버와 보조 클래스
│   │   │   ├── network/         # ApiService와 RetrofitClient
│   │   │   ├── ui/              # MVVM 로그인, 메인, 언어 모듈
│   │   │   ├── utils/           # 언어, MD5, 저장소, 크래시, 결제 유틸
│   │   │   └── widget/          # 커스텀 뷰와 레이아웃
│   │   ├── res/                 # 레이아웃, drawable, values, swXXXdp 치수
│   │   ├── assets/              # 내장 OpenSans 폰트
│   │   ├── jniLibs/             # 두 ABI용 JPush 코어(libjcore216.so)
│   │   └── env/                 # dev / test / pro 호스트 설정
│   └── build.gradle.kts
├── docs/api/                    # 백엔드 API 레퍼런스
├── docs/images/                 # README 아키텍처 이미지
├── screenshot/                  # 앱 스크린샷
├── gradle/libs.versions.toml    # 플러그인 및 의존성 버전
├── gradlew / gradlew.bat        # Gradle wrapper 9.5.1
└── .github/workflows/android.yml
```

## 호환성 및 알려진 제한

| 영역 | 상태 |
| --- | --- |
| Android 버전 | API 24–34 지원, `compileSdk`는 36 |
| CPU 아키텍처 | `arm64-v8a`와 `armeabi-v7a`만 지원하며 x86/x86_64 에뮬레이터에는 네이티브 라이브러리가 없습니다 |
| 서명 | Git 관리 대상이 아닌 `keystore.properties`로 설정합니다. 이전 데모 키스토어는 현재 트리에서 제거했지만 Git 이력에는 남아 있으므로 배포 전에 교체(rotate)하세요 |
| 비밀번호 처리 | 레거시 데모 흐름은 MD5로 비밀번호를 해시합니다. 실제 계정을 다루기 전에 현대적인 비밀번호 KDF로 교체하세요 |
| 더보기 페이지 | 알림, 보안 센터, About은 현재 자리 표시자 토스트만 표시합니다. 언어 전환과 GitHub 링크는 구현되어 있습니다 |
| 백엔드 데이터 | API 문서에 따르면 사용자 조회 응답에 여전히 `password` 필드가 포함됩니다. 클라이언트는 이를 무시해야 하며 실제 사용자 데이터로 이 구성을 사용해서는 안 됩니다 |
| 환경 선택 | 기본 debug와 release는 `pro`만 연결합니다. `dev`와 `test`를 사용하려면 `getHOST(...)`를 수정해야 합니다 |

## FAQ

<details>
<summary><b>iMoney는 실제 운영 가능한 은행 앱인가요?</b></summary>

아닙니다. 오픈소스 학습 및 레퍼런스 프로젝트입니다. UI, 샘플 계정, API 데이터, 데모용 서명 설정은 개발과 데모 용도로만 사용해야 합니다.
</details>

<details>
<summary><b>x86 에뮬레이터에서 실행되지 않는 이유는 무엇인가요?</b></summary>

네이티브 라이브러리가 `arm64-v8a`와 `armeabi-v7a`에만 제공됩니다. ARM 시스템 이미지, 실제 기기, 또는 누락된 ABI 아티팩트를 직접 추가해 사용하세요.
</details>

<details>
<summary><b>서버 코드는 어디에 있나요?</b></summary>

함께 제공되는 Java 웹 프로젝트는 [xinpengfei520/iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb)입니다. 현재 배포된 백엔드의 API 계약은 [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md)에 있습니다.
</details>

<details>
<summary><b>내 서버에 연결하려면 어떻게 하나요?</b></summary>

`app/src/main/env/pro/config.properties`의 호스트를 수정하거나, `app/build.gradle.kts`에서 `getHOST("pro")`를 `dev` / `test`로 바꾸고 해당 환경 파일을 편집하세요. 호스트는 `BuildConfig`에 컴파일되므로 변경 후 다시 빌드해야 합니다.
</details>

<details>
<summary><b>versionCode가 딱 떨어지는 숫자가 아닌 이유는 무엇인가요?</b></summary>

`versionCode`가 `git rev-list HEAD --count`에서 계산되어 커밋마다 증가하기 때문입니다. CI도 같은 이유로 전체 git 이력을 체크아웃합니다.
</details>

## 로드맵

- [ ] 서버 측에서 애플리케이션 데이터를 MySQL에 저장합니다.
- [ ] 앱과 서버 사이에 오가는 데이터를 암호화하고 검증합니다.
- [ ] Pgyer 피드백을 연동합니다.
- [ ] Xiaomi 계산기를 참고한 세금 계산 기능을 추가합니다.
- [ ] 가계부 기능을 추가합니다.
- [ ] 더보기 페이지의 자리 표시자 항목을 실제 화면으로 교체합니다.

## 기여하기

기여를 환영합니다.

1. 저장소를 포크합니다.
2. 브랜치를 만듭니다: `git checkout -b feat/my-feature`.
3. [Conventional Commits](https://www.conventionalcommits.org/) 규칙으로 커밋합니다.
4. [Pull Request](https://github.com/xinpengfei520/iMoney/pulls)를 열고 검증한 내용을 설명합니다.

버그를 발견했다면 기기 모델, Android 버전, logcat 발췌를 첨부해 [Issue](https://github.com/xinpengfei520/iMoney/issues)를 등록해 주세요.

## 작성자

**Vance** ([@xinpengfei520](https://github.com/xinpengfei520))

## 라이선스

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

전체 내용은 [LICENSE](LICENSE)를 참조하세요.

## 감사의 글

- UI 도구를 제공한 [eleme/UETool](https://github.com/eleme/UETool), [PhilJay/MPAndroidChart](https://github.com/PhilJay/MPAndroidChart), [youth5201314/banner](https://github.com/youth5201314/banner).
- 플랫폼 SDK를 제공한 Bugly, GrowingIO, JPush, MobTech, Pgyer.
- 함께 제공되는 서버 프로젝트 [iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb).
- Issue와 Pull Request를 보내 주신 모든 기여자.

---

이 프로젝트가 도움이 되었다면 ⭐를 눌러 주세요.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=xinpengfei520/iMoney&type=Date)](https://star-history.com/#xinpengfei520/iMoney&Date)
