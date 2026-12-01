# ChargeClock（充電時計）— フォーク・開発向けメモ

充電中向けの全画面デジタル時計アプリです。Kotlin / Jetpack Compose。広告・課金はありません。

- **applicationId / namespace:** `com.kmmm_engineering.chargeclock`
- **対応:** minSdk 29（Android 10）、compileSdk / targetSdk 36
- **言語:** 英語・日本語（システム言語に合わせる設定もあり）
- **ライセンス:** ソースは MIT（[`LICENSE`](LICENSE)）。DSEG フォントは SIL Open Font License（`fonts/dseg/` と `fonts/dseg/DSEG-LICENSE.txt`）。HoloColorPicker は Apache License 2.0

ストアや独自の applicationId で公開する場合は、**パッケージ名（`namespace` / `applicationId`）を変更し、自分の署名鍵を使ってください。** 元の ID やアップロード鍵のまま公開しないでください。充電開始での自動起動は意図的に未実装です。

## 主な機能

- 没入型の黒背景時計（日付＋曜日、時刻、バッテリー%、充電中は稲妻、10 ブロック残量バー）
- 待機輝度、タップで約 5 秒明るくする、有機 EL 向けの表示位置シフト
- ダブルタップのあとスライダーをスライドして設定を開く
- ホームウィジェット（Compact 2x1 / Full 4x2）。時計テーマに追従する
- 時計テーマ: Default（システムフォント）、Classic Digital（数字と `:` は DSEG 7 セグ、その他は 14 セグ）、14SEG Digital（DSEG 14 セグ）。デジタルテーマでは曜日表示は英語固定
- 省電力表示: 放電中の待機時に真っ黒にする（遅延はすぐ / 1・2・3・5・10 分）、待機時に秒を隠す。真っ黒のあいだは 1 回タップで起こす（そのタップでは設定に入らない）。ウィジェットには適用しない
- Discord: 設定した閾値をまたいだときだけ通知（放電中は以下、充電中は以上）。テスト送信あり

設計メモとスケッチは `design/`（`REQUIREMENTS.md` は初期要件で、ウィジェット・テーマ・省電力表示は後から足しています）。

## 構成

- `app/src/main/java/com/kmmm_engineering/chargeclock/`
  - `ChargeClockApp.kt` — Application。DataStore とウィジェット更新の再アーム
  - `MainActivity.kt` — 時計／設定のホスト
  - `battery/BatteryMonitor.kt` — 充電・残量
  - `data/UserSettings.kt`, `data/SettingsRepository.kt` — 設定モデルと DataStore
  - `discord/` — 閾値またぎ判定と通知（`ThresholdAlertEvaluator.kt`, `ThresholdFireTracker.kt`, `ProcessThresholdSession.kt`, `DiscordNotifier.kt`）
  - `ui/` — `ClockScreen.kt`, `SettingsScreen.kt`, `UnlockSlider.kt`, `IdleDisplayPolicy.kt`
  - `ui/theme/` — `Theme.kt`, `ClockFonts.kt`
  - `util/Formatters.kt`, `util/DiscordIconSaver.kt`
  - `widget/` — Compact / Full の Provider と更新・スケジューラ
- `app/src/main/res/` — 文字列（`values` / `values-ja`）、DSEG フォント、ウィジェット layout、アイコン
- `app/src/test/` — JVM ユニットテスト（`androidTest` は無し）
- `app/build.gradle.kts` — SDK、バージョン、署名、`-PappRev`
- `keystore.properties.example` — 署名設定の見本（実ファイルは git 管理外）

## 必要な環境

- **JDK 17**（`sourceCompatibility` / `targetCompatibility` / `jvmTarget` とも 17）
- **Android SDK 36**（Android Gradle Plugin 8.7.3、Kotlin 2.0.21、Gradle 8.9（wrapper）、Compose BOM 2024.10.01）
- SDK の場所は `local.properties` の `sdk.dir`、または環境変数 `ANDROID_HOME`（`local.properties` は gitignore 済み。Android Studio が通常生成する）

## ビルドとテスト

Release の ABI は `arm64-v8a` と `armeabi-v7a` のみです。Release は minify + R8 です。

```bash
# デバッグ APK
./gradlew :app:assembleDebug

# リリース APK（任意で -PappRev。設定画面に「1.0.7 rev001」のように出る。AAB では付けない）
./gradlew :app:assembleRelease -PappRev=001

# Play 提出用 AAB（-PappRev は付けない。設定画面は versionName のみ）
./gradlew :app:bundleRelease

# JVM ユニットテスト（実機不要）
./gradlew :app:testDebugUnitTest
```

成果物は `app/build/outputs/apk/` または `app/build/outputs/bundle/` に出ます。`*.apk` / `*.aab` は gitignore 済みです。

バージョンは `app/build.gradle.kts` の `defaultConfig`（`versionCode` と `versionName`）で管理します。Google Play に上げる場合、`versionCode` は前回提出より大きい整数である必要があります。

## 署名

`app/build.gradle.kts` は、リポジトリ直下の `keystore.properties` を読んで release 署名を設定します。キーは `storeFile` / `storePassword` / `keyAlias` / `keyPassword` です。見本をコピーして、**自分で作ったキーストア**を指すように書いてください。

```bash
cp keystore.properties.example keystore.properties
```

`keystore.properties` が無いときは、release ビルドも debug 鍵で署名されます（ローカル確認用）。ストア提出には自分のアップロード鍵が必要です。`keystore.properties`、`*.jks`、`*.keystore` はすでに gitignore されています。コミットしないでください。

## Discord 通知

Webhook URL や閾値はアプリ内の設定に保存します（DataStore。開発者サーバへは送りません）。設定画面の「Discord Webhook URL」に、自分で発行した Webhook を入力し、放電中／充電中の閾値を選びます。空のままだと通知しません。テスト送信ボタンで到達確認できます。プロセス起動直後の最初のサンプルでは閾値をまたいでも通知せず、同一プロセス内の以降のまたぎだけ送ります。

## 開発時の約束

- 既存の Kotlin / Compose の書き方に合わせる
- 変更後は `./gradlew :app:testDebugUnitTest` を通す
- キーストア、パスワード、Webhook URL などの秘密情報はリポジトリに入れない
