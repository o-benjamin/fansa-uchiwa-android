# Maestro の流れ（動作確認の自動化）

画面の操作を YAML に書いて、エミュレータで自動で流す（[Maestro](https://maestro.dev/)）。#463 で入れた。

画面の動きが変わる変更と、アプリの依存ライブラリを追加・更新する変更は、ここの流れで動作を確かめる（`AGENTS.md`）。何を流すかは「いつ流すか」、流れでは確かめられず人に頼むものは「人の確認に残すもの」。

| ファイル | 流れ | かかる時間（実測） |
|---|---|---|
| `basic-flow.yaml` | 起動 → テンプレートからうちわを1つ作る → デザインを保存 → 画像として保存（リワードのテスト広告を閉じる）→ 設定画面 | 59秒（Maestro の起動を含む。2026-12-30、`Pixel_10`・API 36.1・端末の言語 en-US） |
| `common/close-in-app-message.yaml` | 流れから呼ぶ部品。アプリ内のお知らせ（Firebase In-App Messaging）が出ていたら閉じる | — |

流れを足したら、この表に足す。

## いつ流すか

| PR・作業 | 流すもの |
|---|---|
| 画面の動きが変わる PR | 変えた画面を操作する流れがあればそれを直し、なければその機能の流れを1本足す。どちらも基本の流れと一緒に流す |
| 流れが操作する画面の文言・`testTag`・テンプレートの id を変える PR | 同じ PR で当たる流れも直して流す。当たる流れは、変える前の文言や id の一部で `git grep -n -e '<一部>' -- .maestro` を引く（長い文言は流れに先頭だけの正規表現で書くことがあるので、文全体では引かない） |
| アプリの依存ライブラリ（`gradle/libs.versions.toml`）を追加・更新する PR | 基本の流れ。流れはアプリの外の表示（お知らせの id、テスト広告の `Reward granted`・`Close`）に頼っていて、Firebase BoM（`gradle/libs.versions.toml` の `firebaseBom`。お知らせを出す Firebase In-App Messaging の版もこれで決まる）や `play-services-ads` を上げると変わりうる。BoM を上げたら、`common/close-in-app-message.yaml` の冒頭のコメントの手順で id を確かめ直し、`.agents/in-app-messaging.md` の「FIAM を更新したら」の確かめも行う |
| API 33 未満で分かれる画面（ぷくぷく効果など）を変える PR | 変えた画面の流れと基本の流れを、`Pixel_10` に加えて `Pixel_4`（minSdk。`.agents/android-cli.md` の「エミュレータ」）でも流す。`Pixel_4` ではまだ流したことがないので、初めて流したらファイルの表にかかる時間を書く |
| リリースの前（release ブランチで、配信版を作る前） | すべての流れ |
| 文書だけ・サーバー（`functions/`）だけ・動きの変わらない整理（リファクタリング） | 流さない。PR 本文の「確認したこと」に流していない理由を書く |

「画面の動きが変わる」には、押したときの動き・画面の移り方のほかに、出る文言・見た目・保存や広告が出る条件など、使う人から見えるものが変わる変更を含む。

R8 に影響する変更（`@Keep` の追加など）の beta ビルドでの確かめは、流れではなく `.agents/r8.md` の「R8 の動作確認は `beta` ビルドタイプで行う」の手順で、`.agents/android-cli.md` の「アプリを手で動かすとき（不具合の調査・R8 の確かめ）」のとおり手で行う（流れは beta では流さない。この文書の「守ること」）。

## 結果の残し方

- PR 本文の「確認したこと」に、端末（エミュレータ名と API レベル）・流した流れ・通ったか・かかった時間・スクリーンショットで確かめたことを書く
- スクリーンショットで見るものは、流れの `takeScreenshot` の上のコメントに書いてある。流した人が画像を開いてそれを見て、見たことを文で書く
- スクリーンショットはリポジトリにも PR にも上げない（コミットすると履歴が重くなる。`gh` では PR に画像を上げられない）
- リリースの前に流した分は、流した release ブランチのコミット・端末・通ったか・かかった時間・画像で見たことを、その版の release ブランチを `master` に入れる PR（「Release vX.Y.Z」。マージは公開のあと）の「確認したこと」に書く。その PR がまだなければ先に作る。スクリーンショットはリリースを進める人に、それぞれ何が見えていれば OK かを添えて見せる（渡し方は自由。リポジトリと PR には上げない）
- 落ちたら、PR を出す前に直す。アプリの不具合ならアプリを、画面の変更に流れが追いついていないなら流れを直す。リリースの前に落ちたら配信版を作らない。Maestro の出力（`--test-output-dir` に残るログと、失敗した画面のスクリーンショット）で原因が分からなければ、`.agents/android-cli.md` の「アプリを手で動かすとき（不具合の調査・R8 の確かめ）」で調べる

## 人の確認に残すもの

流れでは確かめられないので、PR 本文の「オーナーに動作確認してほしいこと」に、操作と期待する結果を書く。

- 2本指の拡大・回転、触り心地
- テスト購入（Play Billing）
- 実機での通知の届き方
- Analytics のイベント・パラメータを足す・変えたとき（画面が変わらなくても。debug ビルドは送らないので、配信版で起こしてもらう。書き方は `.agents/analytics.md`）
- 広告の配置・形式を変えたときの、本番の広告の出方（流れはテスト広告。配信版は本番の広告が出るので、広告の本体は押さない）
- AI 素材の生成（サーバーの回数を使い、debug ビルドでは App Check のデバッグトークンの登録が要る。`.agents/firebase-auth-app-check.md`）
- Play の更新の画面（In-App Updates。ストアから入れたアプリでしか出ない）
- ほかに流れにできない理由があるもの（理由も書く）

## 守ること

- 流すのは **debug ビルドとエミュレータだけ**
  - debug：テスト広告で、Analytics・Crashlytics も送らない（`app/src/debug/AndroidManifest.xml`）
  - beta：テスト広告だが、計測は送る。流れは毎回新しいインストールとして起動して保存まで進むので、自動の操作が本番の数字に混ざる。流さない
  - release：本番の広告が出る。流さない
  - `appId` はどのビルドも `com.fansauchiwa` なので、Maestro の側では止められない。流す前に毎回、この文書の「流し方」のとおり `./gradlew :app:installDebug` で入れ直す（beta と debug は同じデバッグ署名なので上書きされる）。迷ったら `adb -s <serial> shell dumpsys package com.fansauchiwa | grep -o DEBUGGABLE` で、出れば debug（beta と release は出ない）
- 流れは毎回 `clearState` でアプリのデータ（作ったうちわも）を消してから始めるので、実機には向けない

## 準備

- Maestro CLI を入れる（[公式の入れ方](https://docs.maestro.dev/getting-started/installing-maestro)）。確かめた版は **2.5.1**（2026-12-30）。書き方は版で変わることがあるので、上げて落ちたら公式の変更点を見る
- Java 17 以上が要る（Maestro が使う）
- 手元で流すだけなので、Maestro のアカウントは要らない（Maestro Cloud は使っていない）

## 流し方

1. エミュレータを起動する：`android emulator start Pixel_10`（`.agents/android-cli.md` の「エミュレータ」）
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
- 画面の要素の名前は `maestro --device <serial> hierarchy --compact` で見られる（流れを書くときはこれで見る。`.agents/android-cli.md` の手で動かす手順は要らない）
- スクリーンショットの名前は、流れの中の順番と画面で `NN-<画面>` にする（例：`01-home`）。`takeScreenshot` の上に、その画像で見るものを1行コメントで書く（「結果の残し方」）
- うちわに描いた文字（名前など）は Canvas に描くので、画面の要素に出ず `assertVisible` で確かめられない。スクリーンショットで見る
