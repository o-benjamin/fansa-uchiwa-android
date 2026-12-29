# Maestro の流れ（動作確認の自動化）

画面の操作を YAML に書いて、エミュレータで自動で流す（[Maestro](https://maestro.dev/)）。#463 で入れた。

| ファイル | 流れ | かかる時間（実測） |
|---|---|---|
| `basic-flow.yaml` | 起動 → テンプレートからうちわを1つ作る → デザインを保存 → 画像として保存（リワードのテスト広告を閉じる）→ 設定画面 | 約55秒（2026-12-30、`Pixel_10`・API 36.1） |

## 守ること

- 流すのは **debug ビルド（テスト広告）とエミュレータだけ**。配信版は本番の広告が出るので、自動で操作しない
- 流れは毎回 `clearState` でアプリのデータを消してから始める。実機の自分の端末に向けない

## 流し方

1. エミュレータを起動する：`android emulator start Pixel_10`（`.agents/android-cli.md`）
2. debug ビルドを入れる：`./gradlew :app:installDebug`
3. 流す（Maestro は Java が要る。既定の Java がない環境では `JAVA_HOME` を付ける）

   ```sh
   JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home \
     maestro --device emulator-5554 test .maestro/basic-flow.yaml --test-output-dir /tmp/maestro-out
   ```

4. スクリーンショットは `--test-output-dir` の `screenshots/` に出る（`01-home.png` 〜 `06-settings.png`）。**必ず `--test-output-dir` をリポジトリの外に向ける**（付けないと今いるフォルダに画像が出る）
5. 失敗したときは、同じフォルダに Maestro のログと失敗した画面のスクリーンショットが残る

## 書き方

- 押す相手は、**画面の文言**か **`testTag`**（`MainActivity` で `testTagsAsResourceId` を有効にしているので、`id:` で指せる。例：`id: template-preview-template_1`）
- ダイアログ（`Dialog`・`AlertDialog`）は別のウィンドウなので、`testTag` が id として出ない。ダイアログの中は文言で押す
- `inputText` は ASCII だけを確実に打てる。日本語の名前は使わない
- 出たり出なかったりするもの（アプリ内のお知らせ・テスト広告）は `runFlow` の `when` で、出たときだけ閉じる。`optional: true` の `tapOn` は見つからないと数秒待つので、毎回出ないものには使わない
- 画面の要素の名前は `maestro --device emulator-5554 hierarchy --compact` で見られる
