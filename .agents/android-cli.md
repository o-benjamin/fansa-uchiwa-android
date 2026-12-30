# Android CLI（API の調べ方と、アプリを手で動かす手順）

Android CLI（`android` コマンド）の使い方。ふだん使うのは「実装の前」の API の調べ方と、Maestro の流れを流す前の「エミュレータ」の起動（`.maestro/README.md` の「流し方」）。

画面の動きが変わる変更の動作確認は、Maestro の流れで行う（`.maestro/README.md`）。ここの「アプリを手で動かすとき」は、コードと Maestro の出力だけでは原因が分からない不具合（流れが落ちたとき・報告された不具合）を調べるときと、R8 に影響する変更を beta ビルドで確かめるとき（`.agents/r8.md`）に使う。流れを書くときに要素の名前を見るのは `maestro hierarchy`（`.maestro/README.md` の「書き方」）。

## 準備（初回のみ）

- `android --version` で入っているか確かめる。なければ https://developer.android.com/tools/agents から入れる
- 公式のスキルを入れる：`android skills add --skill=android-cli --agent=claude-code --project=.`（`.claude/skills/android-cli/` に入る。Google の配布物のためコミットしない）

## 実装の前

- Android の API・ライブラリを新しく使うとき、書き方に自信がないときは、記憶で書かずに `android docs search <キーワード>` で調べ、`android docs fetch <URL>` で本文を読む（非推奨になった API や移行ガイドを見落とさないため）

## エミュレータ（流れを流すとき・手で動かすとき）

使うエミュレータ（`android emulator list` で確認。なければ `android emulator create` で作る）：
- `Pixel_10`（API 36.1 = targetSdk）：最初に使う端末
- `Pixel_4`（API 29 = minSdk）：API 33 以上でしか動かない機能（ぷくぷく効果など）の分岐を確かめるとき

起動は `android emulator start <名前>`（起動が終わるまで待って戻る）。

## アプリを手で動かすとき（不具合の調査・R8 の確かめ）

1. 「エミュレータ」の端末を起動する（ふつうは `Pixel_10`）
2. `./gradlew :app:assembleDebug` でビルドし、`android run --device=<serial> --apks=app/build/outputs/apk/debug/app-debug.apk --activity=com.fansauchiwa.MainActivity` で起動する（serial は `adb devices` で確認）。R8 の確かめ（`.agents/r8.md`）では、代わりに `./gradlew :app:installBeta` で beta ビルドを入れる（beta は Analytics を送るので、確かめる機能だけを操作する）
3. 変更した画面まで操作し、確かめる
   - まず `android layout --device=<serial>`（画面の要素と座標の JSON）。操作後の差分だけ見たいときは `--diff`
   - 見た目（色・重なり・画像）は `adb -s <serial> exec-out screencap -p > <ファイル>.png` で撮り、画像を必ず見る
   - 操作は `adb -s <serial> shell input tap <x> <y>` / `input text` / `input swipe`
4. `adb -s <serial> logcat -d | grep "FATAL EXCEPTION"` でクラッシュがないか確かめる
5. 動かした場合は、PR 本文の「確認したこと」に、端末（エミュレータ名と API レベル）・確かめた操作・結果を書く

## 注意

- 実機がつながっていると、`android screen capture` は端末を選べずに失敗する。スクリーンショットは上の `adb -s <serial> exec-out screencap -p` を使う
- ツールチップやポップアップは `android layout` に出ないことがある。画面の状態が layout と合わないときはスクリーンショットで確かめる
- アイコンだけのボタンや色の選択肢には `contentDescription` がなく、layout に名前が出ない。座標とスクリーンショットで特定する（新しく作る UI では `contentDescription` を付ける。`.agents/ui.md` の Semantics の規約に従う）
- debug ビルドはテスト広告を使う。本番の広告を自分でタップしない
