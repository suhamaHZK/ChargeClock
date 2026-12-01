# ChargeClock（充電時計）— エージェント向けメモ

Android 向けの充電中フルスクリーン時計アプリです。Kotlin / Jetpack Compose。広告・課金なし。リポジトリは GitHub `suhamaHZK/ChargeClock`（package / applicationId: `com.kmmm_engineering.chargeclock`）。ソースは MIT。DSEG フォントは SIL OFL、HoloColorPicker は Apache 2.0 です。

**対応:** minSdk 29（Android 10）、compileSdk / targetSdk 36。言語は英語・日本語（システム言語フォロー可）。充電開始での自動起動は意図的に未実装です。

## 主な機能

- 没入型の黒背景時計（日付＋曜日、時刻、バッテリー%、充電中は稲妻、10 ブロック残量バー）
- ホームウィジェット（Compact 2x1 / Full 4x2）。時計テーマに追従する
- 時計テーマ: Default（システムフォント）、Classic Digital（数字・`:` は DSEG 7 セグ、その他は 14 セグ）、14SEG Digital（DSEG 14 セグ）。デジタルテーマ時の曜日表示は英語固定
- Discord Webhook: 放電中は閾値以下、充電中は閾値以上へ**またいだときだけ**通知（テスト送信あり）。Webhook URL は絶対に共有・コミットしない
- 省電力表示: 「放電中待機時は真っ黒にする」（OLED 向け、遅延はすぐ / 1・2・3・5・10 分、初期値 1 分）と「待機時は秒を隠す」。真っ黒中は描画と位置ずらしを止め、1 回タップで起こす（そのタップでは設定に入らない）。充電開始で時計表示に戻る。ウィジェットには適用しない。Discord の閾値判定はそのまま動く

その他の設定（輝度、文字色、強制横画面、表示サイズ、12/24・秒、日付形式、抜去で終了、自動スリープなど）は `design/REQUIREMENTS.md` も参照。同メモは初期要件で、ウィジェット・テーマ・省電力表示は後から足しているため最新とは限らない。

## ディレクトリ構成

- `app/src/main/java/com/kmmm_engineering/chargeclock/`
  - `ChargeClockApp.kt` — Application。DataStore とウィジェット更新の再アーム
  - `MainActivity.kt` — 時計／設定のホスト。バッテリー監視、待機表示、Discord 判定
  - `battery/BatteryMonitor.kt` — 充電・残量
  - `data/UserSettings.kt`, `data/SettingsRepository.kt` — 設定モデルと DataStore
  - `discord/` — `ThresholdAlertEvaluator.kt`（Activity / ウィジェット共通）、`ThresholdFireTracker.kt`（またぎ判定とシード）、`ProcessThresholdSession.kt`（プロセス初回ゲート）、`DiscordNotifier.kt`
  - `ui/ClockScreen.kt`, `SettingsScreen.kt`, `UnlockSlider.kt`, `IdleDisplayPolicy.kt`（待機・真っ黒の純関数ルール）
  - `ui/theme/Theme.kt`, `ClockFonts.kt`
  - `util/Formatters.kt`, `util/DiscordIconSaver.kt`
  - `widget/` — Compact / Full の Provider、`ClockWidgetUpdater.kt`、`WidgetAlarmScheduler.kt`、`WidgetTimeTickRegistrar.kt`、`WidgetUpdateReceiver.kt`、`WidgetTextBitmap.kt`
- `app/src/main/res/` — 文字列（`values` / `values-ja`）、DSEG フォント、ウィジェット layout / xml、`raw/discord_icon_256.png`
- `app/src/test/` — JVM ユニットテスト（計器テスト用 `androidTest` は無し）
  - `discord/ProcessThresholdSessionTest.kt`, `discord/ThresholdFireTrackerTest.kt`
  - `ui/IdleDisplayPolicyTest.kt`, `widget/WidgetAlarmSchedulerTest.kt`
- `design/REQUIREMENTS.md` とスケッチ、`fonts/dseg/`（元フォントとライセンス）
- `keystore.properties.example` — 署名プロパティの見本（実ファイルは git 管理外）

## ビルド

**JDK 17 必須**（`compileOptions` / `jvmTarget` とも 17）。この box では次を使う。

```bash
export JAVA_HOME=/home/box/jdks/jdk-17.0.20.1+1
export PATH="$JAVA_HOME/bin:$PATH"
export ANDROID_HOME="${ANDROID_HOME:-/home/box/Android/Sdk}"
```

AGP 8.7.3 / Kotlin 2.0.21 / Gradle 8.9（wrapper）/ Compose BOM 2024.10.01。Release の ABI は `arm64-v8a` と `armeabi-v7a` のみ。minify + R8 あり。

```bash
# サイドロード用 APK。-PappRev はゼロ埋め 3 桁（例: 001）。設定画面は「1.0.7 rev001」のように出る
./gradlew :app:assembleRelease -PappRev=001

# Play 提出用 AAB。-PappRev は付けない（APP_REV は空、設定画面は versionName のみ）
./gradlew :app:bundleRelease

# JVM ユニットテスト（実機不要）
./gradlew :app:testDebugUnitTest
```

`keystore.properties` があるときは release はアップロード鍵で署名される。無いときは debug 鍵（従来の `*-release-debugsigned-*.apk` と同じ）。サイドロード用の debug 署名 APK を作るときは、実ファイルを退避して「無い状態」で `assembleRelease` する。Gradle の出力は `app/build/outputs/`。配布用のリネーム先は後述。

ビルドが失敗したら、回避策を試す前に失敗内容を報告する。

## バージョン

`app/build.gradle.kts` の `defaultConfig` で管理する。現行は **versionCode 107 / versionName 1.0.7**。

- 更新のたびに `versionCode` は **必ず +1**。セマンティックバージョンへの換算や、飛ばしての増加はしない
- `versionName` は独立（見た目の版として付ける。versionCode から機械的に作らない）

## 署名

- リポジトリ直下の `keystore.properties`（`.gitignore` 済み）。キーは `storeFile` / `storePassword` / `keyAlias` / `keyPassword`。見本は `keystore.properties.example`
- 実際に使っているアップロード鍵のエイリアスは `upload`（example のプレースホルダとは限らない）
- キーストア（`*.jks` / `*.keystore` および `.bak`）とパスワードは **絶対にコミットしない**
- `keystore.properties` の中身は読まない・表示しない。鍵の検証（keystore の中身確認）はユーザーから明示されない限り行わない

## 成果物の置き場所と名前

成果物は git に入れない（`*.apk` / `*.aab` は ignore）。コピー先は Nextcloud の `ChargeClock-dev/`。引継ぎは Nextcloud の `handoff/HANDOFF-充電時計.md`。

| 種類 | ファイル名 |
|------|------------|
| サイドロード APK（debug 署名） | `ChargeClock-<versionName>-release-debugsigned-revNNN.apk` |
| Play 提出 AAB（アップロード署名） | `ChargeClock-<versionName>-uploadsigned.aab` |

例: `ChargeClock-1.0.7-release-debugsigned-rev001.apk`、`ChargeClock-1.0.7-uploadsigned.aab`。

## 作業ルール

- **コミット・プッシュ、および破壊的操作は、ユーザーの明示指示があるときだけ**行う
- Discord の Webhook URL やトークン、パスワード、キーストアの中身はチャット・コミット・ログに出さない
- 卓常カレンダーと次の仕様を共有している（変更するときは両方を意識する）
  - Discord 用アイコンの保存先ディレクトリ: `DCIM/KMMM-Engineering`（充電時計は `DiscordIconSaver`、ファイル名 `chargeclock-discord-icon.png`）
  - プロセス起動直後（コールドスタート）の閾値判定はシードのみ。プロセスが死んでいるあいだにまたいでも通知しない。同一プロセス内の次回以降は本当のまたぎを通知する
