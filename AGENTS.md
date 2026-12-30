# Fansa Uchiwa (Android) - AI Agent Instructions

Jetpack Compose (Material 3) + MVVM / UDF の Android アプリ。Kotlin・ライブラリのバージョンは `gradle/libs.versions.toml` を参照。

## 常に守るルール

- 実装後の確認は、ユニットテストと Lint（`./gradlew testDebugUnitTest lintDebug`）を通してください（依存ライブラリを追加・更新したときは、R8 を通す `./gradlew :app:assembleBeta` も通してください。`.agents/r8.md`）。さらに、画面の動きが変わる変更では Maestro の流れを足すか直して、アプリの依存ライブラリ（`gradle/libs.versions.toml`）を追加・更新する変更では基本の流れを、エミュレータと debug ビルドで流してください（`.maestro/README.md` の「いつ流すか」）。PR 本文は `.github/pull_request_template.md` の節に沿って書き、流した結果は「確認したこと」に、流れでは確かめられないもの（`.maestro/README.md` の「人の確認に残すもの」）は「オーナーに動作確認してほしいこと」に操作と期待する結果を書いてください。
- コードは最新の Kotlin 記法（Trailing Lambdas 等）で書いてください。
- 他ファイルのオブジェクトを `com.fansauchiwa~` から始まる完全修飾名で書かず、import してください。
- class / interface / object / enum class / data class は原則1ファイルに1つだけ定義してください。
- タスクと関係ないリファクタリング（命名の変更・書き直し・整形）は同じ PR に混ぜず、Issue を立てて別の PR にしてください。タスクに必要な整理は同じ PR でかまいません（`.agents/coding-style.md`）。

## 作業内容に応じて参照するドキュメント

以下は必要なときだけ読んでください（該当する作業を始める前に必ず読むこと）。

| 作業内容 | ドキュメント |
|---|---|
| 色・文字列・dp サイズを扱う | `.agents/resources.md` |
| ViewModel / UiState / Repository / DataSource を作成・変更する | `.agents/architecture.md` |
| Kotlin コードを新規作成・変更する（メソッド分割・共通化・ファイル構成・変更の範囲） | `.agents/coding-style.md` |
| コンポーザブル・Preview・Haptic・Semantics を作成・変更する | `.agents/ui.md` |
| テストを作成・変更する、ロジックを追加する | `.agents/testing.md` |
| ステッカー・フォントを追加・削除する、並び順や NEW ラベルを変える、素材のライセンス台帳を直す | `.agents/sticker-font-order.md` |
| テンプレートを足す、debug ビルドの候補を変える | `.agents/template-candidates.md` |
| リリースビルド設定・ProGuard ルール・`@Keep` を扱う、依存ライブラリを追加・更新する | `.agents/r8.md` |
| Analytics のイベント・パラメータを追加・変更する、分析用のコードを扱う | `.agents/analytics.md` |
| Remote Config の値（アプリを出し直さずに変える値）を読む・足す、`affiliate_materials`・`daily_prompts`（今日のお題）を設定する・止める、`ai_material_enabled`（AI素材の入口）を開ける・止める、更新を促す版（`min_version_code`・`force_version_code`）を上げる | `.agents/remote-config.md` |
| 更新後のお知らせ・新機能の案内（Firebase In-App Messaging のキャンペーン）を出す・止める、ボタンの行き先を足す、Firebase BoM を上げる（FIAM の版もこれで決まる）、アプリの持ち主が変わる | `.agents/in-app-messaging.md` |
| 外部サービス・SDK を足す・替える・外す、外へ送るデータ（Analytics のパラメータを含む）・サーバーに保存するもの・保存期間を変える、バックアップの決まり（`backup_rules.xml`・`data_extraction_rules.xml`）を変える、プライバシーポリシー（`web/public/privacy-policy.html`・`docs/privacy-policy.html`）を直す | `.agents/privacy-policy.md` |
| AI 素材のサーバーを呼ぶ、匿名ログイン・App Check・Play Integrity の設定を扱う、アプリの持ち主が変わる | `.agents/firebase-auth-app-check.md` |
| 回数券の購入（Play Billing）を扱う、Billing Library を更新する、特定商取引法に基づく表記（`web/public/tokushoho.html`）を直す、アプリの持ち主が変わる | `.agents/play-billing.md` |
| プッシュ通知（お知らせ）を送る・通知の許可を聞く場面を変える・通知チャンネルやトピックを扱う、通知を足す、アプリの持ち主が変わる | `.agents/push-notifications.md` |
| コミットメッセージを作成する | `.agents/commit-message.md` |
| サーバー（`functions/` の Cloud Functions）を作成・変更する、出す・止める、Secret を入れ替える | `functions/README.md` |
| 画面の動きが変わる変更を確かめる（Maestro の流れを流す・足す・直す）、流れが操作する画面の文言・`testTag`・テンプレートの id を変える、アプリの依存ライブラリ（`gradle/libs.versions.toml`）を追加・更新する | `.maestro/README.md` |
| Android の API を調べる（`android docs search`）、エミュレータを起動する、流れでは原因が分からない不具合をアプリを手で動かして調べる | `.agents/android-cli.md` |

## ルールの追加方法

- コードに関する方針が新たに決まったら、該当する `.agents/*.md` に追記してください（該当がなければ新規作成し、上の表に登録する）。
- このファイルと `CLAUDE.md` は全セッションで読み込まれるため、ほぼすべての作業に関係する最小限の内容だけを記載してください。
- `.agents/*.md` を `@` で import しないでください（常時読み込まれてしまうため）。
