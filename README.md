# ミックス読み上げ

日本語と英語が混じった文章を、日本語は日本語の声・英語は英語の声で読み上げるWebアプリ（iPhone Safari/Chrome向け）。
Web Speech API（speechSynthesis）を使用。APIキー不要。

- `index.html` が本体（文章入力・貼り付けだけならこの1ファイルで動く）
- PDF読み込み用に `lib/`（pdf.js 3.11.174, Apache-2.0）を同梱。PDFを開いた時だけ読み込む
- Word（.docx）・テキスト（.txt）はライブラリ不要（自前でzipを展開）
- 文章・設定・読み方辞書は端末の localStorage に保存（PDFの中身は保存しない）
- Safariの共有ボタン > ホーム画面に追加 で、アプリのように使えます
