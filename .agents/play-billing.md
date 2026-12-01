# 回数券の購入（Play Billing）

AI 素材の回数券（#348）を Google Play で買う仕組み。アプリは Play で買い、購入トークンをサーバー（`verifyPurchase`）に送る。サーバーが Play に購入を確かめて回数を足し、消費する。サーバー側の決まりは `functions/README.md` の「verifyPurchase」。

- **コードの場所**:
    - `data/infra/PlayBillingRemoteSource.kt`：Play Billing Library を呼ぶのはここだけ。アイテム ID `TICKET_PRODUCT_ID` もここ。
    - `data/repository/TicketPurchaseRepository.kt`：Play で買い、サーバーに送る。購入と送り直しは同時に走らせない。
    - `edit/aimaterial/AiMaterialViewModel.kt`：購入の案内（AI 素材の画面の中のカード）の状態と計測。

- **決まり**:
    - アプリは消費しない（`consumeAsync` を呼ばない）。消費はサーバーが回数を足したあとに行います。アプリが消費すると、回数を足す前に通信が切れたとき、払った人に回数が渡りません。
    - 値段はコードに書かず、Play から取って出します（公開後に Play の価格実験で変えるため）。回数（5回）と期間（6か月）はサーバーと同じ値をアプリにも書いています（`AiMaterialUiState.kt`）。変えるときはサーバーとアプリの両方を直し、アプリを出し直してください。出回っている古い版は前の値を出し続けます。
    - 足せていない購入（コンビニ払いがあとで済んだ・足す前に通信が切れた）は、AI 素材の画面に来た・戻ったときと、購入の案内を開いたときにサーバーへ送り直します。
    - AI 素材を長く止める・提供をやめるときは、入口を閉じた時点で期限が来ていなかった回数券に残りの回数があれば、その購入を Play Console で全額返金します（一部を使っていても全額）。期限は延ばしません（6か月を超えると資金決済法の対象になるため。`functions/README.md` の「verifyPurchase」）。「長く」とみなすのは、入口を閉じてから30日たっても再開する日を決められないときです（#439）。手順は `functions/README.md` の「止める」の「長く止める・提供をやめる」です。
    - Crashlytics には、端末・アカウント・通信の都合で起きる Play のエラー（`PlayBillingException.isCausedByDeviceOrNetwork`）とサーバーの断りを残しません。それ以外の Play のエラー（アイテムが見つからない・呼び方の誤りなど）は設定や実装の誤りなので残します。サーバーの断り（`verification_failed` が続くなど）は Cloud Logging で追います（`functions/README.md` の「困ったとき（回数券。Cloud Logging で探す）」）。

- **動かすための設定（コードの外）**:
    1. Play Console のデベロッパー アカウントにお支払いプロファイル（販売者アカウント）をつなぐ。ないとアプリ内アイテムを売れません。
    2. Play Billing Library の入ったビルド（`com.android.vending.BILLING` の権限が入る）をテスト版のトラックに上げてから、アプリ内アイテムを作る。作り方は `functions/README.md` の「本番に出す」の、アプリ内アイテム（消費型）を ID `ai_material_ticket_5` で作る手順です。
    3. 購入を試す Google アカウントを、Play Console の「設定 > ライセンス テスト」に登録する。登録した人はテスト用のお支払い方法で買えて、請求されません。「数分後に承認される」テストカードを選ぶと、支払い待ち（コンビニ払いと同じ流れ）を試せます。
    4. debug と beta も applicationId は `com.fansauchiwa` なので、ライセンス テスターなら Play の購入を試せます（試せないときは、Android Developers の「Google Play Billing Library の統合をテストする」で条件を確かめてください）。購入の案内に「今は回数券を買えません」と出たら、2 のアイテムが有効か、端末の Google アカウントが 3 に入っているかを確かめてください。

- **Play Billing Library の更新**:
    - Play は Billing Library のメジャー版ごとに、アプリの更新を受け付けなくなる期限を決めています。期限が近づくと Play Console に警告が出ます。
    - 上げるときは `gradle/libs.versions.toml` の `billing` を変え、ユニットテストと `assembleBeta`（R8）まで通してください（`.agents/r8.md`）。

- **特定商取引法に基づく表記**（`web/public/tokushoho.html`）:
    - 回数券を売るには、このページが要ります（消費者庁「特定商取引法ガイド」の通信販売）。購入の案内からリンクしています（`AiMaterialScreen.kt` の `COMMERCIAL_TRANSACTIONS_URL`）。
    - 販売業者・所在地・電話番号は「ご請求があれば、遅滞なく電子メールでお知らせします」と書いて省いています。省いてよいのは、請求に実際に遅滞なく（買うかを決める前に十分な余裕をもって）答えるときだけです。`fansauchiwa.app@gmail.com` の受信箱はこまめに見て、請求が来たら、販売業者（このアプリを売っている人。Play Console のお支払いプロファイルの名義人）の戸籍上の氏名・住所・電話番号を、数日のうちにメールで返してください。ページに名前を載せるなら、戸籍上の氏名か登記した商号にします（屋号やアプリ名だけでは足りません。消費者庁の通信販売広告 Q&A の Q15〜Q17）。
    - 次を変えたら、ページも直してください：
        - 回数券の期間と期限の決め方（上の「決まり」、`functions/README.md` の「verifyPurchase」）
        - 回数券を使う順番（期限の近いものから。`functions/src/quota.ts`）
        - うまく作れなかったときに回数を戻す動き（`functions/README.md` の「generateMaterial」）
        - 作れたか確かめられなかったときに、回数を使わずに作り直す時間と回数（最初に回数を使ってから15分・1回まで。`functions/README.md` の「作り直し」、`functions/src/quota.ts` の `REDO_WINDOW_MS`。エラー文 `ai_material_error_unconfirmed` も同じことを書いている）
        - 回数券でも作れなくなるとき（全体の安全上限 `totalDailyLimit` は `functions/README.md` の「設定」、入口スイッチは同じく「止める」）
        - 長く止める・提供をやめるときの残りの回数券の扱い（この文書の「決まり」。ページの「使える期間と条件」と「返品・キャンセル」の両方）
        - 返金で残りの回数を取り消す動き（`functions/README.md` の「revokeVoidedPurchases」）
        - 足せていない購入を送り直すきっかけ（上の「決まり」）と、消費しないまま3日たつと Play が返金する動き
        - 回数券をひもづける先（匿名ログインの ID。`.agents/firebase-auth-app-check.md`）
        - 問い合わせで添えてもらう注文番号の形（`GPA.…`）
        - 問い合わせで添えてもらう利用者 ID の見出しと場所（`strings.xml` の `settings_user_id` と、見分けるために名前を出している `settings_installation_id`。場所は `settings/SettingsScreen.kt` の `AppInfoSection` で、設定画面のいちばん下。プライバシーポリシー（`web/public/privacy-policy.html`・`docs/privacy-policy.html`）の「データの保存期間と削除」も同じ見出しと場所を案内しているので、`.agents/privacy-policy.md` も見る。ほかに案内している先（AI 素材のエラー文・`functions/README.md`）は `.agents/firebase-auth-app-check.md` の「利用者の ID を画面に出す」）
        - AI 素材が作れたか確かめられなかったときの文言（`strings.xml` の `ai_material_error_unconfirmed`。ページは書き出しの「作れたか確かめられませんでした」を引いている）
        - `minSdk`（動作環境。`app/build.gradle.kts`）
        - 問い合わせのアドレス
    - 値段と1回の購入の回数はページに書かず、購入の案内（見出しは「回数券を買う」）に表示するとしているので、変えてもページは直さなくてかまいません。
    - 末尾の日付：初めて出すときは「制定」の日を出す日に直します。そのあと中身を変えたら、制定の日は残し、「YYYY年M月D日 改定」を足して出す日にします。
    - 出すのは `firebase deploy --only hosting -m "<ブランチ>@<コミット>"` です（`<コミット>` は `git rev-parse --short HEAD`。プロジェクトは `.firebaserc` の `default`。`-m` の文は Firebase コンソールの Hosting の「リリース履歴」に出ます）。`functions/README.md` の「本番に出す（オーナーの承認が要る）」と同じく、承認を取ってから出してください。ブランチにマージしただけでは出ません。出るのは作業ツリーの中身なので、コミットしていない変更がない状態で出してください。出すコミットは、マージしない枝でも push しておいてください（次に出す人が、下の確かめでそのコミットと比べるため）。
        - `web/public` の中がまるごと置き換わります。AdMob が読む `app-ads.txt` とプライバシーポリシー（`.agents/privacy-policy.md`）もここにあるので、古いブランチから出すと、ほかのページが前の版に戻ります。ふだんは `master` から出してください。`master` に入る前に出すとき（`release/vX.Y.Z` で直したポリシーを製品版の前に出す、`functions/README.md` の「入口を初めて開ける前に」など）は、出したいページの入ったブランチのうち、次の確かめで差分が出したいファイルだけになるものから出してください。
        - 出す前に、リリース履歴でいま出ている版の `-m` に書いたコミットを見て、`git diff <そのコミット> -- web/public` が出したいファイルだけかを確かめてください（`-m` のない版なら `git diff origin/master -- web/public`）。`master` より先の版が出ているときに `master` から出すと、その先の分（例：`release/vX.Y.Z` から出した表記のページ）が消えます。
        - 出す前に、出すブランチの `web/public/privacy-policy.html` の「お問い合わせ」に問い合わせのメールの扱い（#416）が入っているかを確かめてください。特定商取引法に基づく表記のページが利用者 ID を添えた連絡を頼むので、問い合わせでメールアドレスと利用者 ID が結びつきます。表記のページのリンク先はこのファイルで、同じ deploy で出ます。Play Console のポリシーの URL がまだ Pages なら、出したらすぐ、Play Console の権限がある人に Hosting の URL に変えてもらってください。ストアの掲載ページから開くポリシーにも、同じ文を出すためです（`.agents/privacy-policy.md` の「公開のしかた」）。
        - 出したあとに `https://fansauchiwa-578d22ff.web.app/tokushoho.html` を開き、末尾の日付が新しくなっているかを確かめてください。

- **持ち主が変わるとき**:
    - アプリを別の Play Console アカウントへ移すときは、移し先にも 1 のお支払いプロファイルが要ります。手数料の段階の登録はデベロッパー アカウントごとなので、移し先で確かめてください。条件は Play Console のヘルプ「アプリを別のデベロッパー アカウントに移行する」で確かめてください。
    - サーバーが Play に購入を確かめる権限（`functions/README.md` の「本番に出す」の招待）もやり直してください。しないと購入の確認がすべて `verification_failed` になります（気づき方は `functions/README.md` の「困ったとき（回数券。Cloud Logging で探す）」）。
    - 特定商取引法に基づく表記のページ（この文書の「特定商取引法に基づく表記」）：
        - 開示の請求に答える役を、新しい持ち主に引き継いでください。
        - 問い合わせの Gmail のアカウントごと引き渡すなら、アドレスは直さなくてかまいません。引き渡さないなら、次の場所でアドレスを直してください。
            - `web/public/tokushoho.html`：連絡先の行と「回数券が追加されない・回数が減ったとき」の行。上の「末尾の日付」のとおり改定の日を足し、Hosting に出す
            - この文書の「特定商取引法に基づく表記」
            - `web/public/privacy-policy.html` と `docs/privacy-policy.html`（中身は同じ。`.agents/privacy-policy.md` の「公開のしかた」）：「改訂」の日も直す。Hosting は表記のページと一緒に出し、Pages は `master` に入れると公開される
            - Play Console のストア掲載情報の連絡先（同じアドレスにしているとき）
        - 問い合わせの Gmail を引き渡さないときは、前の受信箱の問い合わせのメールをすべて新しい受信箱へ移し、前の受信箱からは消してください。プライバシーポリシーの「お問い合わせ」で、期限を決めずに保存し、頼まれたら消すと書いているためです（前の受信箱に残すと、頼まれても消せません）。過去30日の返信は、`functions/README.md` の generateMaterial の「困ったとき（Cloud Logging で探す）」で手での戻しを数えるのにも使います。
        - 法人が引き継ぐときは、表示することが変わります（代表者または通信販売に関する業務の責任者の氏名などが加わります）。特定商取引法ガイドで確かめて、ページを直してください。
        - リンク先は Firebase Hosting の既定のドメインで、Firebase プロジェクトを替えると、出回っている古い版のリンクは元のページを開き続けます。プロジェクトごと移してください。
    - プライバシーポリシーの URL は、`.agents/privacy-policy.md` の「公開のしかた」の「URL を使っている場所」を見てください。v2.12.x までのアプリは GitHub Pages の URL を開くので、Pages を止めるまで（#451）リポジトリの名前と持ち主を変えないでください。
