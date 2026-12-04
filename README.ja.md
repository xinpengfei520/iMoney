# iMoney

**Kotlin 製 Android 金融アプリ — MVVM/MVP、Retrofit、チャート、決済、プッシュ通知、多言語対応を 1 つの実行可能なリファレンスに。**

[English](README.md) · [简体中文](README.zh-CN.md) · **日本語** · [한국어](README.ko.md)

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
  <img src="docs/images/architecture.webp" alt="iMoney のアーキテクチャ: UI 層、プレゼンテーション層、データ・ネットワーク層、外部サービス" width="100%" />
</p>

<p align="center">
  <sub>UI → プレゼンテーション層 → Retrofit/OkHttp → iMoney REST API と各種プラットフォーム SDK。</sub>
</p>

<p align="center">
  <a href="https://github.com/xinpengfei520/iMoney/releases/latest">
    <img src="https://img.shields.io/badge/Download_2.0.8-success?style=for-the-badge" alt="iMoney をダウンロード" />
  </a>
</p>

---

## 目次

- [このプロジェクトについて](#このプロジェクトについて)
- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [動作環境](#動作環境)
- [インストール](#インストール)
- [クイックスタート](#クイックスタート)
- [使い方](#使い方)
- [API リファレンス](#api-リファレンス)
- [プロジェクト構成](#プロジェクト構成)
- [互換性と既知の制限](#互換性と既知の制限)
- [FAQ](#faq)
- [ロードマップ](#ロードマップ)
- [コントリビューション](#コントリビューション)
- [作者](#作者)
- [ライセンス](#ライセンス)
- [謝辞](#謝辞)
- [Star History](#star-history)

## このプロジェクトについて

iMoney は 2016 年から続くオープンソースの Android 金融プロジェクトです。2.x 系では Kotlin へ書き直し、すべての画面を ViewBinding に移行し、従来の MVP 契約に加えて MVVM の基盤を用意しました。結果として、4 タブの金融ダッシュボード、商品一覧、チャート、ログインと 9 点ジェスチャーロック、Alipay 連携、プッシュ通知、分析 SDK、アプリ内アップデートを備えた、小さくても一通りのアプリになっています。

学習・リファレンス用のプロジェクトであり、本番運用向けの銀行アプリではありません。すべての層が単一の `app` モジュールに収まっているため、Fragment から ViewModel または Presenter、OkHttp へと続くリクエストの流れを追い、同じコードを 1 つの Gradle コマンドで実機に載せて確認できます。

## 機能

- ✅ **Kotlin ファースト** — `app/src/main/java` 配下の 110 ファイルはすべて Kotlin です。2.0.0 で Java から Kotlin への移行を完了しました。
- ✅ **4 タブの金融ダッシュボード** — ホーム、投資、資産、その他を `RadioGroup` + `Fragment` で構成し、`FragmentManager` の show/hide で切り替えます。投資タブは `ViewPager2` + `TabLayout` で、タップによる切り替えに対応します。
- ✅ **MVP と MVVM の併用** — 契約ベースの MVP（`IView` / `IPresenter` / `IModel`）と、`ViewModel` + `LiveData` を使う基底 Activity が同じアプリに共存します。
- ✅ **全面的な ViewBinding** — Activity、Fragment、Adapter、カスタムウィジェットが生成された Binding クラスを使い、`findViewById` を呼びません。
- ✅ **Retrofit + OkHttp の通信層** — 動的な `@Url` を使う単一の `ApiService`、シングルトンの `RetrofitClient`、FastJson による解析、ビルド時に注入される API ホスト。
- ✅ **チャート** — MPAndroidChart による棒グラフ、折れ線グラフ、円グラフの画面。
- ✅ **ログインとジェスチャーロック** — 電話番号 + 認証コードのログイン、MD5 によるパスワードハッシュ（旧デモコード）、アプリ起動用の 9 点パターンロック。
- ✅ **決済・プッシュ・グロース SDK** — Alipay SDK の jar、JPush、Bugly のクラッシュレポート、GrowingIO の分析、Pgyer のアプリ内アップデート。
- ✅ **多言語と画面適応** — 中国語を既定とし、英語・繁体字中国語のリソース、アプリ内の言語切り替え、`values-swXXXdp` による寸法セットを提供します。
- ✅ **デバッグ専用ツール** — LeakCanary と UETool は debug ビルドのみに含まれ、release では no-op アーティファクトに置き換わります。

## アーキテクチャ

```mermaid
graph TB
    subgraph UI["UI 層"]
        Main["MainActivity<br/>ホーム · 投資 · 資産 · その他"]
        Screens["ガイド · ログイン · ユーザー情報<br/>ジェスチャーロック · チャート例"]
    end
    subgraph Presentation["プレゼンテーション層"]
        VM["ViewModel + LiveData"]
        MVP["MVP 契約<br/>IView · IPresenter · IModel"]
    end
    subgraph Data["データ層"]
        Api["ApiService<br/>Retrofit + OkHttp + FastJson"]
        Prefs["SpUtil<br/>SharedPreferences"]
    end
    subgraph Services["外部サービス"]
        Backend["iMoney REST API<br/>api.vance.xin"]
        SDKs["Alipay · JPush · Bugly<br/>GrowingIO · MobSMS · Pgyer"]
    end
    UI --> Presentation
    Presentation --> Data
    Data --> Backend
    Presentation --> SDKs
    Data --> Prefs
```

- **UI 層** — `MainActivity` が `HomeFragment2`、`InvestFragment`、`MeFragment`、`MoreFragment` を保持します。ガイド、ログイン、ユーザー情報、ジェスチャーロック、チャート例は独立した Activity です。
- **プレゼンテーション層** — 既存画面は `MvpBaseActivity` + `MvpBasePresenter` と契約パッケージを使用し、新しい画面は `BaseVmActivity` + `ViewModel` + `LiveData` を使用します。
- **データ層** — `RetrofitClient` が単一の OkHttp クライアント（接続・読み取り・書き込みのタイムアウトは各 10 秒）を生成し、`ApiService` が `@Url` 付きの `@GET`/`@POST` を宣言します。レスポンスは `ResponseBody` として返り、FastJson で解析されます。`SpUtil` は SharedPreferences をラップし、セッション、言語、ジェスチャー状態を保存します。
- **外部サービス** — `BuildConfig.HOST` はビルド時に注入されます。Alipay、JPush、Bugly、GrowingIO、MobSMSSDK、Pgyer は `App` で初期化されます。

典型的なリクエストは Fragment から始まり、ViewModel または Presenter が契機となり、`ApiService` と OkHttp を経由して、JSON として画面に戻ります。元のモジュール解説は [project_dev.md](project_dev.md)（中国語）にあります。

## 動作環境

| 項目 | 要件 |
| --- | --- |
| プラットフォーム | Android 7.0（API 24）以上 |
| SDK レベル | `minSdk` 24 · `targetSdk` 34 · `compileSdk` 36 |
| ビルド実行環境 | JDK 17 |
| ビルドツール | Gradle 9.5.1（wrapper）· Android Gradle Plugin 9.2.1 · Kotlin 2.2.10 |
| ABI | `arm64-v8a` と `armeabi-v7a` のみ |
| IDE | Android Studio（最新安定版） |

## インストール

### 方法 1: ビルド済み版をインストール

`v*` タグを push するたびに GitHub Actions が署名済み APK をビルドし、Release に添付します。[GitHub Releases](https://github.com/xinpengfei520/iMoney/releases/latest) から最新の APK をダウンロードし、端末で「提供元不明のアプリ」のインストールを許可して開きます。Android 7.0 以上が必要です。

> Release APK はリポジトリの Secrets に保存されたキーストアで CI が署名します。署名材料はリポジトリにコミットされません。

### 方法 2: ソースからビルド

```bash
git clone https://github.com/xinpengfei520/iMoney.git
cd iMoney
./gradlew assembleDebug
```

debug APK は `app/build/outputs/apk/debug/app-debug.apk` に出力されます。release ビルドは次のとおりです。

```bash
./gradlew assembleRelease
```

出力ファイル名は `iMoney_android_V2.0.8_<versionCode>_<yyyy-MM-dd>.apk` で、`versionCode` は `git rev-list HEAD --count` から計算されます。初回ビルド時に Gradle wrapper が Gradle 9.5.1 をダウンロードするため、JDK 17 を事前にインストールしておいてください。

### Release 署名の設定

Release ビルドは、プロジェクトルートの Git 管理外 `keystore.properties` から署名設定を読み込みます：

```properties
storeFile=/absolute/path/to/release.jks
storePassword=your-store-password
keyAlias=your-key-alias
keyPassword=your-key-password
```

このファイルは秘密にし、絶対にコミットしないでください。ない場合、`assembleRelease` は未署名 APK を生成します。CI は `KEYSTORE_BASE64`、`KEYSTORE_STORE_PASSWORD`、`KEYSTORE_KEY_ALIAS`、`KEYSTORE_KEY_PASSWORD` の Secrets から再作成します。エイリアスとキーパスワードを省略した場合は、エイリアスは `android`、キーパスワードはストアパスワードが使われます。

## クイックスタート

```bash
# debug APK をビルドし、接続済みの端末にインストール
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk

# または同梱タスクで release をビルド、インストール、MainActivity を起動
./gradlew assembleRelease
./gradlew :app:installApk
./gradlew :app:launchApp
```

`:app:launchApp` は `adb shell am start com.xpf.p2p/.MainActivity` を実行します。`:app:installApk` がインストールするのは **release** APK なので、先に `assembleRelease` を実行してください。Release ビルドには署名設定が必要です。[Release 署名の設定](#release-署名の設定)を参照してください。

### API 環境の切り替え

API ホストは `BuildConfig.HOST` にコンパイルされます。現在、debug と release の両方が `app/src/main/env/pro/config.properties`（`https://api.vance.xin`）を読み込みます。別の環境を使うには、`app/build.gradle.kts` の `getHOST("pro")` を `dev` または `test` に変更し、`app/src/main/env/dev/` または `app/src/main/env/test/` の設定ファイルを編集してください。変更後は再ビルドが必要です。

## 使い方

1. **初回起動** — ガイドページ（`GuideActivity`）が一度だけ表示され、その後ログイン画面とメイン画面に進みます。
2. **メイン画面** — 下部に 4 つのタブがあります。ホーム（バナーとおすすめ商品）、投資（すべて / おすすめ / 人気のタブ）、資産（未ログイン時はログインを促すダイアログ）、その他。
3. **ログイン** — 電話番号と認証コードでログインするか、ゲストとして試用します。
4. **アカウントセキュリティ** — `AccountSafeActivity` で 9 点ジェスチャーパターンを有効化・再設定できます。有効にすると、`MeFragment` が `GestureVerifyActivity` を開いて検証します。
5. **チャート** — `BarChartActivity`、`LineChartActivity`、`PieChartActivity` は独立した MPAndroidChart のデモ画面です。
6. **言語** — 「その他」→「多言語」で `MultiLanguageActivity` を開きます。選択内容は保存され、次回起動時に反映されます。
7. **アップデート** — 「その他」ページに現在のバージョンとこの GitHub リポジトリへのリンクがあります。release ビルドでは Pgyer の更新 SDK も利用できます。

<p align="center">
  <img src="screenshot/image1.png" alt="iMoney のスプラッシュ画面" width="24%" />
  <img src="screenshot/image2.png" alt="iMoney のログイン画面" width="24%" />
  <img src="screenshot/image3.png" alt="iMoney のホーム画面と商品詳細" width="24%" />
</p>

<p align="center">
  <sub>スプラッシュ、ログイン、ホーム画面。以前のリリース（v1.4.5）から撮影したもので、現在のビルドも同じ流れを保ちつつ「その他」ページを刷新しています。</sub>
</p>

## API リファレンス

クライアントは Retrofit 経由で iMoney REST API と通信します。JWT のエンベロープや静的 JSON ルートを含む完全なリクエスト/レスポンス仕様は [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md)（中国語、API v1.0.8）にあります。

| 用途 | エンドポイント | 認証 |
| --- | --- | --- |
| ログインして JWT を発行 | `POST /imoney/token/login` | 公開 |
| 旧クライアントのログイン | `POST /imoney/login` | 公開 |
| 顧客の登録 | `POST /imoney/customer/add` | 公開 |
| ユーザー情報の取得 | `GET /imoney/user/{id}` | Bearer token |
| 学生データの取得 | `GET /imoney/student/all` | Bearer token |
| 静的ショッピング / JSON データ | `GET /imoney/{name}` | 公開 |

クライアントの入口:

| 種類 | 場所 |
| --- | --- |
| `ApiService` — Retrofit インターフェース | `app/src/main/java/com/xpf/p2p/network/ApiService.kt` |
| `RetrofitClient` — OkHttp/Retrofit シングルトン | `app/src/main/java/com/xpf/p2p/network/RetrofitClient.kt` |
| 環境ごとのホスト | `app/src/main/env/{dev,test,pro}/config.properties` |
| ベース URL | `https://api.vance.xin` |

## プロジェクト構成

```text
iMoney/
├── app/                         # 唯一のアプリケーションモジュール
│   ├── libs/                    # Alipay、MobSMS、FastJson の jar
│   ├── src/main/
│   │   ├── java/com/xpf/p2p/
│   │   │   ├── activity/        # ガイド、ログイン、ユーザー情報、ジェスチャー、チャート
│   │   │   ├── adapter/         # RecyclerView / ViewPager アダプター
│   │   │   ├── base/            # BaseActivity、BaseFragment、MVP 基底
│   │   │   ├── constants/       # API URL、SharedPreferences キー、イベント
│   │   │   ├── entity/          # 商品、ユーザー、ジェスチャー点のモデル
│   │   │   ├── fragment/        # ホーム、投資、資産、その他、商品一覧
│   │   │   ├── jpush/           # JPush レシーバーと補助クラス
│   │   │   ├── network/         # ApiService と RetrofitClient
│   │   │   ├── ui/              # MVVM のログイン、メイン、言語モジュール
│   │   │   ├── utils/           # 言語、MD5、ストレージ、クラッシュ、決済ユーティリティ
│   │   │   └── widget/          # カスタムビューとレイアウト
│   │   ├── res/                 # レイアウト、drawable、values、swXXXdp 寸法
│   │   ├── assets/              # 同梱の OpenSans フォント
│   │   ├── jniLibs/             # 両 ABI 向け JPush コア（libjcore216.so）
│   │   └── env/                 # dev / test / pro のホスト設定
│   └── build.gradle.kts
├── docs/api/                    # バックエンド API リファレンス
├── docs/images/                 # README 用アーキテクチャ画像
├── screenshot/                  # アプリのスクリーンショット
├── gradle/libs.versions.toml    # プラグインと依存のバージョン
├── gradlew / gradlew.bat        # Gradle wrapper 9.5.1
└── .github/workflows/android.yml
```

## 互換性と既知の制限

| 領域 | 状態 |
| --- | --- |
| Android バージョン | API 24–34 をサポート。`compileSdk` は 36 |
| CPU アーキテクチャ | `arm64-v8a` と `armeabi-v7a` のみ。x86/x86_64 エミュレーターにはネイティブライブラリがありません |
| 署名 | Git 管理外の `keystore.properties` で設定します。旧デモキーストアは現在のツリーから削除しましたが Git 履歴には残っているため、リリース前にローテーションしてください |
| パスワード処理 | 旧デモフローでは MD5 でパスワードをハッシュします。実際のアカウントを扱う前に現代的なパスワード KDF に置き換えてください |
| その他ページ | 通知、セキュリティセンター、About は現在プレースホルダーのトーストのみです。言語切り替えと GitHub リンクは実装済みです |
| バックエンドデータ | API ドキュメントによると、ユーザー検索の応答には依然として `password` フィールドが含まれます。クライアントは無視し、実際のユーザーデータでこの構成を使わないでください |
| 環境選択 | 既定の debug と release は `pro` のみを参照します。`dev` と `test` を使うには `getHOST(...)` を変更します |

## FAQ

<details>
<summary><b>iMoney は本番運用できる銀行アプリですか？</b></summary>

いいえ。オープンソースの学習・リファレンス用プロジェクトです。UI、サンプルアカウント、API データ、デモ用の署名設定は開発とデモのみを目的としています。
</details>

<details>
<summary><b>x86 エミュレーターで動かないのはなぜですか？</b></summary>

ネイティブライブラリは `arm64-v8a` と `armeabi-v7a` のみ提供されています。ARM システムイメージ、実機、または不足している ABI の成果物を自分で追加してください。
</details>

<details>
<summary><b>サーバー側のコードはどこにありますか？</b></summary>

姉妹プロジェクトの Java Web アプリケーションは [xinpengfei520/iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb) です。現在デプロイされているバックエンドの API 契約は [docs/api/iMoney-API接口文档.md](docs/api/iMoney-API接口文档.md) にあります。
</details>

<details>
<summary><b>自分のサーバーに接続するには？</b></summary>

`app/src/main/env/pro/config.properties` のホストを変更するか、`app/build.gradle.kts` の `getHOST("pro")` を `dev` / `test` に変更して該当ファイルを編集します。ホストは `BuildConfig` にコンパイルされるため、変更後は再ビルドが必要です。
</details>

<details>
<summary><b>versionCode が丸い数字でないのはなぜですか？</b></summary>

`versionCode` は `git rev-list HEAD --count` から取得するため、コミットごとに増えます。CI も同じ理由で完全な git 履歴をチェックアウトします。
</details>

## ロードマップ

- [ ] サーバー側でアプリケーションデータを MySQL に保存する。
- [ ] アプリとサーバーの間でやり取りするデータを暗号化・検証する。
- [ ] Pgyer のフィードバックを統合する。
- [ ] Xiaomi 電卓に倣った税金計算機能を追加する。
- [ ] 家計簿機能を追加する。
- [ ] 「その他」ページのプレースホルダーを実際の画面に置き換える。

## コントリビューション

コントリビューションを歓迎します。

1. リポジトリをフォークします。
2. ブランチを作成します: `git checkout -b feat/my-feature`。
3. [Conventional Commits](https://www.conventionalcommits.org/) に従ってコミットします。
4. [Pull Request](https://github.com/xinpengfei520/iMoney/pulls) を作成し、検証した内容を記載します。

バグを見つけた場合は、端末モデル、Android バージョン、logcat の抜粋を添えて [Issue](https://github.com/xinpengfei520/iMoney/issues) を作成してください。

## 作者

**Vance**（[@xinpengfei520](https://github.com/xinpengfei520)）

## ライセンス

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

全文は [LICENSE](LICENSE) を参照してください。

## 謝辞

- UI ツールを提供してくださった [eleme/UETool](https://github.com/eleme/UETool)、[PhilJay/MPAndroidChart](https://github.com/PhilJay/MPAndroidChart)、[youth5201314/banner](https://github.com/youth5201314/banner)。
- 各種プラットフォーム SDK を提供してくださった Bugly、GrowingIO、JPush、MobTech、Pgyer。
- 姉妹サーバープロジェクト [iMoneyJavaWeb](https://github.com/xinpengfei520/iMoneyJavaWeb)。
- Issue と Pull Request を送ってくださったすべての貢献者。

---

このプロジェクトが役に立ったら、⭐ を付けていただけると嬉しいです。

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=xinpengfei520/iMoney&type=Date)](https://star-history.com/#xinpengfei520/iMoney&Date)
