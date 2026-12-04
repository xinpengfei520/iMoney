# iMoney

**一个 Kotlin Android 金融应用：MVVM/MVP、Retrofit、图表、支付、推送与国际化，一个可直接运行的参考项目。**

[English](README.md) · **简体中文** · [日本語](README.ja.md) · [한국어](README.ko.md)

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
  <img src="docs/images/architecture.webp" alt="iMoney 架构：UI 层、表现层、数据与网络层、外部服务" width="100%" />
</p>

<p align="center">
  <sub>UI → 表现层 → Retrofit/OkHttp → iMoney REST API 与平台 SDK。</sub>
</p>

<p align="center">
  <a href="https://github.com/xinpengfei520/iMoney/releases/latest">
    <img src="https://img.shields.io/badge/Download_2.0.9-success?style=for-the-badge" alt="下载 iMoney" />
  </a>
</p>

---

## 目录

- [为什么选择这个项目](#为什么选择这个项目)
- [功能特性](#功能特性)
- [架构](#架构)
- [环境要求](#环境要求)
- [安装集成](#安装集成)
- [快速开始](#快速开始)
- [使用方法](#使用方法)
- [API 参考](#api-参考)
- [项目结构](#项目结构)
- [兼容性与已知限制](#兼容性与已知限制)
- [常见问题](#常见问题)
- [路线图](#路线图)
- [贡献指南](#贡献指南)
- [作者](#作者)
- [许可证](#许可证)
- [致谢](#致谢)
- [Star History](#star-history)

## 为什么选择这个项目

iMoney 从 2016 年起就是一个开源的 Android 金融项目。2.x 版本用 Kotlin 重写了代码，把所有页面迁移到 ViewBinding，并在原有 MVP 契约之外补充了 MVVM 基类。留下来的是一套小而完整的应用：四标签金融首页、理财产品列表、图表、登录与九宫格手势锁、支付宝集成、消息推送、数据统计以及应用内更新。

它是一个学习与参考项目，而不是生产级银行应用。所有分层都集中在单个 `app` 模块里，你可以沿着一次请求，从 Fragment 经过 ViewModel 或 Presenter 一直到 OkHttp，再跟随响应回到界面；一条 Gradle 命令就能把同一份代码跑到设备上。

## 功能特性

- ✅ **Kotlin 优先的代码库** —— `app/src/main/java` 下的 110 个文件全部是 Kotlin；2.0.0 版本完成了 Java 到 Kotlin 的迁移。
- ✅ **四标签金融首页** —— 首页、投资、资产、更多，使用 `RadioGroup` + `Fragment`，通过 `FragmentManager` 的 show/hide 切换；投资页使用 `ViewPager2` + `TabLayout`，支持点击切换。
- ✅ **MVP 与 MVVM 并存** —— 基于契约的 MVP（`IView` / `IPresenter` / `IModel`）与 `ViewModel` + `LiveData` 基类 Activity 共同存在于同一个应用。
- ✅ **全面使用 ViewBinding** —— Activity、Fragment、Adapter 和自定义控件都通过生成的 Binding 类加载布局，不再调用 `findViewById`。
- ✅ **Retrofit + OkHttp 网络层** —— 单个 `ApiService` 通过动态 `@Url` 发起请求，`RetrofitClient` 提供单例，FastJson 负责解析，API 域名在构建期注入。
- ✅ **图表** —— 基于 MPAndroidChart 的柱状图、折线图和饼图页面。
- ✅ **登录与手势锁** —— 手机号 + 验证码登录、MD5 密码散列（历史演示代码），以及用于进入应用的九宫格手势密码。
- ✅ **支付、推送与增长 SDK** —— 支付宝 SDK jar、极光推送、Bugly 崩溃上报、GrowingIO 数据统计和蒲公英应用内更新。
- ✅ **国际化与屏幕适配** —— 默认中文，提供英文和繁体中文资源，内置语言切换，并按 `values-swXXXdp` 提供多套尺寸。
- ✅ **仅调试可用的工具** —— LeakCanary 与 UETool 只进入 debug 构建，release 中使用 no-op 依赖替代。

## 架构

```mermaid
graph TB
    subgraph UI["UI 层"]
        Main["MainActivity<br/>首页 · 投资 · 资产 · 更多"]
        Screens["引导 · 登录 · 用户信息<br/>手势锁 · 图表示例"]
    end
    subgraph Presentation["表现层"]
        VM["ViewModel + LiveData"]
        MVP["MVP 契约<br/>IView · IPresenter · IModel"]
    end
    subgraph Data["数据层"]
        Api["ApiService<br/>Retrofit + OkHttp + FastJson"]
        Prefs["SpUtil<br/>SharedPreferences"]
    end
    subgraph Services["外部服务"]
        Backend["iMoney REST API<br/>api.vance.xin"]
        SDKs["支付宝 · 极光推送 · Bugly<br/>GrowingIO · MobSMS · 蒲公英"]
    end
    UI --> Presentation
    Presentation --> Data
    Data --> Backend
    Presentation --> SDKs
    Data --> Prefs
```

- **UI 层** —— `MainActivity` 承载 `HomeFragment2`、`InvestFragment`、`MeFragment` 和 `MoreFragment`；引导、登录、用户信息、手势锁和图表示例由独立 Activity 实现。
- **表现层** —— 旧页面使用 `MvpBaseActivity` + `MvpBasePresenter` 与契约包；较新的页面使用 `BaseVmActivity` + `ViewModel` + `LiveData`。
- **数据层** —— `RetrofitClient` 构建唯一的 OkHttp 客户端（连接、读取、写入超时均为 10 秒），`ApiService` 通过 `@Url` 声明 `@GET`/`@POST`，响应以 `ResponseBody` 返回后交给 FastJson 解析；`SpUtil` 封装 SharedPreferences，保存会话、语言和手势状态。
- **外部服务** —— `BuildConfig.HOST` 在构建期注入；支付宝、极光推送、Bugly、GrowingIO、MobSMSSDK 和蒲公英均在 `App` 中初始化。

一次典型请求从 Fragment 发起，由 ViewModel 或 Presenter 触发，经过 `ApiService` 和 OkHttp，最后以 JSON 形式回到界面。原始模块说明见 [project_dev.md](project_dev.md)。

## 环境要求

| 项目 | 要求 |
| --- | --- |
| 平台 | Android 7.0（API 24）及以上 |
| SDK 版本 | `minSdk` 24 · `targetSdk` 34 · `compileSdk` 36 |
| 构建运行时 | JDK 17 |
| 构建工具 | Gradle 9.5.1（wrapper）· Android Gradle Plugin 9.2.1 · Kotlin 2.2.10 |
| ABI | 仅支持 `arm64-v8a` 和 `armeabi-v7a` |
| IDE | Android Studio（最新稳定版） |

## 安装集成

### 方式一：安装预编译版本

每次推送 `v*` 标签，GitHub Actions 都会构建签名 APK 并附加到 Release。请从 [GitHub Releases](https://github.com/xinpengfei520/iMoney/releases/latest) 下载最新 APK，在设备上允许「安装未知来源应用」，然后打开安装。系统要求 Android 7.0 及以上。

> Release APK 由 CI 使用仓库 Secrets 中的签名证书签名，签名材料不会提交到仓库。

### 方式二：从源码构建

```bash
git clone https://github.com/xinpengfei520/iMoney.git
cd iMoney
./gradlew assembleDebug
```

debug APK 输出到 `app/build/outputs/apk/debug/app-debug.apk`。如需 release 构建：

```bash
./gradlew assembleRelease
```

输出文件名为 `iMoney_android_V2.0.9_<versionCode>_<yyyy-MM-dd>.apk`，其中 `versionCode` 由 `git rev-list HEAD --count` 计算。首次构建时 Gradle wrapper 会下载 Gradle 9.5.1，机器上需要预先安装 JDK 17。

### 配置 release 签名

release 构建从项目根目录中已被 Git 忽略的 `keystore.properties` 读取签名配置：

```properties
storeFile=/absolute/path/to/release.jks
storePassword=你的-store-密码
keyAlias=你的-key-别名
keyPassword=你的-key-密码
```

该文件必须保密，切勿提交。没有它时，`assembleRelease` 会产出未签名 APK。CI 会用仓库 Secrets 中的 `KEYSTORE_BASE64`、`KEYSTORE_STORE_PASSWORD`、`KEYSTORE_KEY_ALIAS` 和 `KEYSTORE_KEY_PASSWORD` 重建该文件；未提供别名和 key 密码时，默认别名为 `android`，key 密码复用 store 密码。

## 快速开始

```bash
# 构建并安装 debug APK 到已连接的设备
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk

# 或者使用内置任务：构建 release、安装并启动 MainActivity
./gradlew assembleRelease
./gradlew :app:installApk
./gradlew :app:launchApp
```

`:app:launchApp` 执行 `adb shell am start com.xpf.p2p/.MainActivity`。`:app:installApk` 安装的是 **release** APK，请先运行 `assembleRelease`。release 构建需要签名配置，详见[配置 release 签名](#配置-release-签名)。

### 选择 API 环境

API 域名会编译进 `BuildConfig.HOST`。目前 debug 与 release 都读取 `app/src/main/env/pro/config.properties`（`https://api.vance.xin`）。如需切换环境，把 `app/build.gradle.kts` 中的 `getHOST("pro")` 改为 `dev` 或 `test`，对应配置文件位于 `app/src/main/env/dev/` 或 `app/src/main/env/test/`，修改后需要重新构建。

## 使用方法

1. **首次启动** —— 引导页（`GuideActivity`）只展示一次，随后进入登录页和主界面。
2. **主界面** —— 底部四个标签：首页（轮播图与产品推荐）、投资（全部理财 / 推荐理财 / 热门理财）、资产（未登录时弹出登录提示）、更多。
3. **登录** —— 使用手机号和验证码登录，或以游客身份试用。
4. **账户安全** —— `AccountSafeActivity` 可以开启并重设九宫格手势密码；开启后，`MeFragment` 会打开 `GestureVerifyActivity` 进行验证。
5. **图表** —— `BarChartActivity`、`LineChartActivity` 和 `PieChartActivity` 是独立的 MPAndroidChart 示例页面。
6. **语言切换** —— 更多 → 多语言打开 `MultiLanguageActivity`，选择结果会被保存，并在下次启动时生效。
7. **更新** —— 更多页展示当前版本并提供本 GitHub 仓库入口；release 构建还可以接入蒲公英更新 SDK。

<p align="center">
  <img src="screenshot/image1.png" alt="iMoney 启动页" width="24%" />
  <img src="screenshot/image2.png" alt="iMoney 登录页" width="24%" />
  <img src="screenshot/image3.png" alt="iMoney 首页与产品详情" width="24%" />
</p>

<p align="center">
  <sub>启动页、登录页和首页，截自较早的版本（v1.4.5）；当前版本保留相同流程，并重新设计了更多页面。</sub>
</p>

## API 参考

客户端通过 Retrofit 访问 iMoney REST API。完整的请求/响应契约、JWT 信封以及静态 JSON 路由见 [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md)（API v1.0.8）。

| 用途 | 接口 | 鉴权 |
| --- | --- | --- |
| 登录并签发 JWT | `POST /imoney/token/login` | 开放 |
| 旧版应用登录 | `POST /imoney/login` | 开放 |
| 注册客户 | `POST /imoney/customer/add` | 开放 |
| 读取用户资料 | `GET /imoney/user/{id}` | Bearer token |
| 读取学生数据 | `GET /imoney/student/all` | Bearer token |
| 静态商城 / JSON 数据 | `GET /imoney/{name}` | 开放 |

客户端入口：

| 类型 | 位置 |
| --- | --- |
| `ApiService` —— Retrofit 接口 | `app/src/main/java/com/xpf/p2p/network/ApiService.kt` |
| `RetrofitClient` —— OkHttp/Retrofit 单例 | `app/src/main/java/com/xpf/p2p/network/RetrofitClient.kt` |
| 环境域名 | `app/src/main/env/{dev,test,pro}/config.properties` |
| 基础地址 | `https://api.vance.xin` |

## 项目结构

```text
iMoney/
├── app/                         # 唯一的应用模块
│   ├── libs/                    # 支付宝、MobSMS、FastJson jar
│   ├── src/main/
│   │   ├── java/com/xpf/p2p/
│   │   │   ├── activity/        # 引导、登录、用户信息、手势、图表
│   │   │   ├── adapter/         # RecyclerView / ViewPager 适配器
│   │   │   ├── base/            # BaseActivity、BaseFragment、MVP 基类
│   │   │   ├── constants/       # API 地址、SharedPreferences 键、事件
│   │   │   ├── entity/          # 产品、用户、手势点等数据模型
│   │   │   ├── fragment/        # 首页、投资、资产、更多、产品列表
│   │   │   ├── jpush/           # 极光推送接收器与辅助类
│   │   │   ├── network/         # ApiService 与 RetrofitClient
│   │   │   ├── ui/              # MVVM 登录、主页与语言模块
│   │   │   ├── utils/           # 语言、MD5、存储、崩溃、支付工具
│   │   │   └── widget/          # 自定义控件与布局
│   │   ├── res/                 # 布局、drawable、values、swXXXdp 尺寸
│   │   ├── assets/              # 内置 OpenSans 字体
│   │   ├── jniLibs/             # 两种 ABI 的极光推送核心库（libjcore216.so）
│   │   └── env/                 # dev / test / pro 环境域名配置
│   └── build.gradle.kts
├── docs/api/                    # 后端 API 文档
├── docs/images/                 # README 架构图
├── screenshot/                  # 应用截图
├── gradle/libs.versions.toml    # 插件与依赖版本
├── gradlew / gradlew.bat        # Gradle wrapper 9.5.1
└── .github/workflows/android.yml
```

## 兼容性与已知限制

| 范围 | 状态 |
| --- | --- |
| Android 版本 | 支持 API 24–34；`compileSdk` 为 36 |
| CPU 架构 | 仅支持 `arm64-v8a` 和 `armeabi-v7a`，x86/x86_64 模拟器没有对应的原生库 |
| 签名 | 通过被 Git 忽略的 `keystore.properties` 配置；旧的演示证书已从当前代码树移除，但仍存在于 Git 历史中，发布前请轮换 |
| 密码处理 | 历史演示流程使用 MD5 对密码做散列；处理真实账户前请改用现代密码 KDF |
| 更多页面 | 消息通知、安全中心、关于目前只弹出占位提示；语言切换与 GitHub 入口已实现 |
| 后端数据 | API 文档指出用户查询响应仍会返回 `password` 字段；客户端应忽略它，且不要用这套代码处理真实用户数据 |
| 环境选择 | 默认 debug 与 release 只接入 `pro`；使用 `dev` 和 `test` 需要修改 `getHOST(...)` |

## 常见问题

<details>
<summary><b>iMoney 是生产级银行应用吗？</b></summary>

不是。它是一个开源的 Android 学习与参考项目。界面、示例账号、API 数据以及演示用签名配置都只用于开发与演示。
</details>

<details>
<summary><b>为什么不能在 x86 模拟器上运行？</b></summary>

项目只为 `arm64-v8a` 和 `armeabi-v7a` 提供了原生库。请使用 ARM 系统镜像、真机，或自行补充缺失 ABI 的产物。
</details>

<details>
<summary><b>服务端代码在哪里？</b></summary>

配套的 Java Web 项目是 [xinpengfei520/iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb)。当前部署后端的接口契约见 [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md)。
</details>

<details>
<summary><b>如何让应用连接我自己的服务器？</b></summary>

修改 `app/src/main/env/pro/config.properties` 中的域名，或在 `app/build.gradle.kts` 中把 `getHOST("pro")` 改为 `dev` / `test` 并编辑对应环境的文件。域名会编译进 `BuildConfig`，修改后必须重新构建。
</details>

<details>
<summary><b>为什么 versionCode 不是整数？</b></summary>

`versionCode` 取自 `git rev-list HEAD --count`，因此会随每次提交增长。CI 也为此拉取完整的 git 历史。
</details>

## 路线图

- [ ] 在服务端把应用数据存入 MySQL。
- [ ] 对应用与服务端之间的数据进行加密和校验。
- [ ] 接入蒲公英意见反馈。
- [ ] 增加仿小米计算器的个税计算功能。
- [ ] 增加记账功能。
- [ ] 用真实页面替换更多页面中的占位入口。

## 贡献指南

欢迎贡献代码。

1. Fork 本仓库。
2. 创建分支：`git checkout -b feat/my-feature`。
3. 使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范提交。
4. 提交 [Pull Request](https://github.com/xinpengfei520/iMoney/pulls)，并说明你验证过的内容。

如果发现 Bug，请提交 [Issue](https://github.com/xinpengfei520/iMoney/issues)，附上设备型号、Android 版本和 logcat 片段。

## 作者

**Vance**（[@xinpengfei520](https://github.com/xinpengfei520)）

## 许可证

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

完整文本见 [LICENSE](LICENSE)。

## 致谢

- [eleme/UETool](https://github.com/eleme/UETool)、[PhilJay/MPAndroidChart](https://github.com/PhilJay/MPAndroidChart) 和 [youth5201314/banner](https://github.com/youth5201314/banner) 提供了 UI 工具支持。
- Bugly、GrowingIO、极光推送、MobTech 和蒲公英提供了平台 SDK。
- 配套服务端项目 [iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb)。
- 所有提交 Issue 和 Pull Request 的贡献者。

---

如果这个项目对你有帮助，欢迎点一个 ⭐。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=xinpengfei520/iMoney&type=Date)](https://star-history.com/#xinpengfei520/iMoney&Date)
