# Maestro の流れ（動作確認の自動化）

画面の操作を YAML に書いて、エミュレータで自動で流す（[Maestro](https://maestro.dev/)）。#463 で入れた。

画面の動きが変わる変更は、ここの流れで動作を確かめる（`AGENTS.md`）。何を流すかは「いつ流すか」、流れでは確かめられず人に頼むものは「人の確認に残すもの」。

| ファイル | 流れ | かかる時間（実測） |
|---|---|---|
| `basic-flow.yaml` | 起動 → テンプレートからうちわを1つ作る → デザインを保存 → 画像として保存（リワードのテスト広告を閉じる）→ 設定画面 | 約58秒（2026-12-30、`Pixel_10`・API 36.1・端末の言語 en-US） |
| `common/close-in-app-message.yaml` | 流れから呼ぶ部品。アプリ内のお知らせ（Firebase In-App Messaging）が出ていたら閉じる | — |

流れを足したら、この表に足す。

## いつ流すか

| PR・作業 | 流すもの |
|---|---|
| 画面の動きが変わる PR | その機能の流れを1本足すか、通る流れを直して、基本の流れと一緒に流す |
| 流れが頼るもの（画面の文言・`testTag`・テンプレートの id）を変える PR | 同じ PR で当たる流れも直して流す。当たる流れは `git grep -n -e '<変える文言や id>' -- .maestro` で引く |
| Firebase In-App Messaging のライブラリ（Firebase BoM）を上げる PR | `common/close-in-app-message.yaml` が使う id を確かめ直し（ファイルの冒頭のコメント）、基本の流れを流す |
| リリースの前（release ブランチ） | すべての流れ |
| 文書だけ・サーバー（`functions/`）だけ・見た目の変わらない整理 | 流さない。PR 本文の「確認したこと」に流していない理由を書く |

## 結果の残し方

- PR 本文の「確認したこと」に、端末（エミュレータ名と API レベル）・流した流れ・通ったか・かかった時間・スクリーンショットで確かめたことを書く
- スクリーンショットはリポジトリにも PR にも上げない（`gh` では PR に画像を上げられず、コミットすると履歴が重くなる）。流した人が画像を開いて見て、確かめたことを文で書く。リリースの前に流した分は、確認する人にリポジトリの外で渡す
- スクリーンショットの名前は、流れの中の順番と画面で `NN-<画面>` にする（例：`01-home`）

## 人の確認に残すもの

流れでは確かめられないので、PR 本文の「オーナーに動作確認してほしいこと」に、操作と期待する結果を書く。

- 2本指の拡大・回転、触り心地
- テスト購入（Play Billing）
- 実機での通知の届き方
- Analytics のイベント・パラメータ（debug ビルドは送らないので、配信版で起こしてもらう。`.agents/analytics.md`）
- ほかに流れにできない理由があるもの（理由も書く）

## 守ること

- 流すのは **debug ビルドとエミュレータだけ**
  - debug：テスト広告で、Analytics・Crashlytics も送らない（`app/src/debug/AndroidManifest.xml`）
  - beta：テスト広告だが、計測は送る。流れは毎回新しいインストールとして起動して保存まで進むので、自動の操作が本番の数字に混ざる。流さない
  - release：本番の広告が出る。流さない
  - `appId` はどのビルドも `com.fansauchiwa` なので、Maestro の側では止められない。流す前に毎回、下の「流し方」のとおり `./gradlew :app:installDebug` で入れ直す（beta と debug は同じデバッグ署名なので上書きされる）。迷ったら `adb -s <serial> shell dumpsys package com.fansauchiwa | grep -o DEBUGGABLE` で、出れば debug（beta と release は出ない）
- 流れは毎回 `clearState` でアプリのデータ（作ったうちわも）を消してから始めるので、実機には向けない

## 準備

- Maestro CLI を入れる（[公式の入れ方](https://docs.maestro.dev/getting-started/installing-maestro)）。確かめた版は **2.5.1**（2026-12-30）。書き方は版で変わることがあるので、上げて落ちたら公式の変更点を見る
- Java 17 以上が要る（Maestro が使う）
- 手元で流すだけなので、Maestro のアカウントは要らない（Maestro Cloud は使っていない）

## 流し方

1. エミュレータを起動する：`android emulator start Pixel_10`（`.agents/android-cli.md`）
2. debug ビルドを入れる：`./gradlew :app:installDebug`
3. 端末の serial を `adb devices` で確かめて（エミュレータが1台なら `emulator-5554`）、流す。既定の Java がない環境では `JAVA_HOME` を付ける（例：Homebrew の openjdk@21）

   ```sh
   JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home \
     maestro --device <serial> test .maestro/basic-flow.yaml --test-output-dir /tmp/maestro-out
   ```

4. スクリーンショットは `--test-output-dir` の `screenshots/` に出る（`01-home.png` 〜 `06-settings.png`）。`--test-output-dir` はリポジトリの外に向ける（付けないと今いるフォルダに画像が出て、コミットに紛れ込む）
5. 失敗したときは、同じフォルダに Maestro のログと失敗した画面のスクリーンショットが残る

## 書き方

- 押す相手は、**画面の文言**か **`testTag`**（debug ビルドでは `MainActivity` が `testTagsAsResourceId` を有効にしているので、`id:` で指せる。例：`id: template-preview-template_1`）
- ダイアログ・ボトムシート・メニュー（`Dialog`・`AlertDialog`・`ModalBottomSheet`・`DropdownMenu`）は別のウィンドウなので、`testTag` が id として出ない。中は文言で押す
- `inputText` は ASCII だけを確実に打てる。日本語の名前は使わない
- 出たり出なかったりするもの（アプリ内のお知らせ・テスト広告）は `runFlow` の `when` で、出たときだけ閉じる。`optional: true` の `tapOn` は、出ていないときも数秒待ってから進むので、流れが遅くなる。出たり出なかったりするものには使わない
- アプリ内のお知らせはあとから出ることがあるので、ホームで押す前に毎回 `common/close-in-app-message.yaml` を呼ぶ
- アプリの外の表示（テスト広告の `Reward granted`・`Close`、お知らせの `collapse_button`・`card_root`）は `strings.xml` を検索しても出てこない。流れのコメントに出どころを書く
- 画面の要素の名前は `maestro --device <serial> hierarchy --compact` で見られる
