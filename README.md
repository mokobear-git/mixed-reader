# ミックス読み上げ

日本語と英語が混じった文章を、日本語は日本語の声・英語は英語の声で読み上げるWebアプリ（iPhone Safari/Chrome向け）。
Web Speech API（speechSynthesis）を使用。

- `index.html` が本体
- PDF読み込み用に `lib/`（pdf.js 3.11.174, Apache-2.0）を同梱。PDFを開いた時だけ読み込む
- Word（.docx）・テキスト（.txt）は自前でzipを展開して読む
- 文章・設定・読み方辞書は端末の localStorage に保存（PDFの中身は保存しない）
- Safariの共有ボタン > ホーム画面に追加 で、アプリのように使えます

## ファイルの開き方

「ファイル」ボタン → 次の3つから選びます。

1. **この端末・iCloud・ファイルアプリ**：設定不要。iPhoneにDropbox/Googleドライブのアプリを入れていれば、ファイルアプリ経由でその中身も選べます。
2. **Dropbox**：下の設定が必要（Dropbox Chooser）。
3. **Google ドライブ**：下の設定が必要（Google Picker）。Googleドキュメントはdocxに書き出して読みます。

## クラウド連携の設定

キーは各自で取得し、アプリの設定画面に入れます（その端末の localStorage にだけ保存。コードには含めません）。
公開URLを `https://mokobear-git.github.io` として説明します。

### Dropbox
1. https://www.dropbox.com/developers/apps で「Create app」（Scoped access、種類は任意）
2. Settings タブの **Chooser / Saver / Embedder domains** に `mokobear-git.github.io` を追加
3. 表示される **App key** を、アプリの設定 > クラウド連携 > Dropbox に貼る

### Google ドライブ
1. https://console.cloud.google.com/ でプロジェクトを作成
2. 「APIとサービス」>「ライブラリ」で **Google Picker API** と **Google Drive API** を有効化
3. 「OAuth同意画面」：外部、公開ステータスは「テスト」、テストユーザーに自分のGoogleアカウントを追加、スコープは `drive.file`
4. 「認証情報」> OAuthクライアントID（種類：ウェブアプリ）。**承認済みのJavaScript生成元**に `https://mokobear-git.github.io` を追加 → **クライアントID**
5. 「認証情報」> APIキーを作成。HTTPリファラーを `https://mokobear-git.github.io/*` に制限 → **APIキー**
6. （任意）プロジェクトの番号を「プロジェクト番号」欄に
7. クライアントID・APIキー（・プロジェクト番号）を、アプリの設定に貼る

> この連携は実際のログインでの動作確認をしていません（部品の呼び出し部分のみ確認）。うまく動かない時は、設定の手順（特に承認済みドメイン/生成元）を確認してください。
