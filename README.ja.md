# Classical Japanese Workbench（古典日本語ワークベンチ）

[English](README.md) | **日本語**

前近代の日本語文献・漢文の読解、翻刻、注釈、翻訳のためのデスクトップアプリです。無料で、ご自分のパソコン上で動作し、作業内容はご自身で管理できるファイルに保存されます。AI 機能（任意）を除き、インターネット接続なしで使えます。

対応環境：**Windows**（10・11、64 ビット）、**Mac**（Apple シリコン、macOS 13 以降）。

## ダウンロード

| | |
|---|---|
| **Windows** | **[インストーラーをダウンロード](https://github.com/xxbroger/classical-japanese-workbench-releases/releases/download/windows-latest/Classical-Japanese-Workbench-windows-setup.exe)**。このリンクからは常に最新の Windows 版が入手できます。 |
| **Mac** | **[インストーラーをダウンロード](https://github.com/xxbroger/classical-japanese-workbench-releases/releases/download/mac-latest/Classical-Japanese-Workbench-mac.dmg)**。初めて開いたときに更新の案内が表示されたら、更新してください。最新版になります。 |

> **Windows 版 1.1.5 以前をお使いの方へ**：新しいバージョンを一度だけ手動でインストールしてください。1.1.5 以前では、*Update and Restart* を押すとアプリが閉じるだけで、更新されません。手順は「[以前の Windows 版からの更新](#以前の-windows-版からの更新)」をご覧ください。

それ以外の場合、ダウンロードは最初の一度だけで済みます。その後はアプリが自動で新しいバージョンを確認し、更新する前に確認を求めます。ダウンロードには必ず上の 2 つのリンクを使ってください。このサイトの *Releases* 一覧にはテスト版（*Pre-release* と表示）も並び、お使いのパソコン用の最新版がいちばん上にあるとは限りません。

### ガイド（Mac 版・PDF・英語）

- **[Quick Start](https://github.com/xxbroger/classical-japanese-workbench-releases/blob/main/guides/Mac-Quick-Start.pdf)**：ダウンロードから最初の翻訳まで、約 15 分で始められます（3 ページ）。
- **[Getting Started Guide](https://github.com/xxbroger/classical-japanese-workbench-releases/blob/main/guides/Mac-Getting-Started-Guide.pdf)**：すべての機能を図入りで順を追って説明し、困ったときの対処法も載せています（22 ページ）。

### Windows へのインストール

1. ダウンロードした `Classical-Japanese-Workbench-windows-setup.exe` をダブルクリックします。
2. 多くの場合、「**Windows によって PC が保護されました**」という画面が表示されます。**詳細情報** をクリックし、**実行** をクリックしてください。この警告は有料の商用証明書を持たないプログラムすべてに表示されるもので、ファイルに問題が見つかったという意味ではありません。
3. 数秒でインストールが完了します。インストールはご自分のユーザーアカウントのみに対して行われ（管理者パスワードは不要）、スタートメニューとデスクトップにアイコンが作られます。

### 以前の Windows 版からの更新

1.1.6 より前の Windows 版をお使いの場合に、一度だけ必要な作業です。お使いのバージョンは Help → About で確認できます。**作業内容は失われません**。インストーラーが置き換えるのはプログラムだけで、テキスト、注、添付ファイル、設定はそのまま残ります。

1. 念のため、以前のバージョンで **File → Save Full Backup (.json)…** を選び、バックアップを保存します（テキストと注が対象で、添付ファイルは含まれません）。
2. アプリを閉じます。アンインストールする必要はありません。
3. [インストーラーをダウンロード](https://github.com/xxbroger/classical-japanese-workbench-releases/releases/download/windows-latest/Classical-Japanese-Workbench-windows-setup.exe)し、上の手順でインストールします。

1.1.6 以降は、*Update and Restart* を押すと自動で更新されます。

### Mac へのインストール

1. `.dmg` を開き、**Classical Japanese Workbench** を **アプリケーション** フォルダにドラッグします。
2. App Store 以外から入手したアプリのため、初回は macOS がブロックします。許可するには **ターミナル**（アプリケーション → ユーティリティ → ターミナル）を開き、次の 1 行を貼り付けて Return キーを押してください。

   ```
   xattr -dr com.apple.quarantine "/Applications/Classical Japanese Workbench.app"
   ```

   これで、アプリと内蔵の OCR 部品から「インターネットからダウンロードした」という印が外れます。（代わりにシステム設定 → プライバシーとセキュリティ →「このまま開く」を使うと、アプリは開いても OCR が使えないことがあります。）
3. アプリケーションフォルダからアプリを開きます。新しいバージョンの案内が表示されたら、**Update and Restart** をクリックしてください。

## 主な機能

### Windows 版 1.1.6・Mac 版 1.2.5 の新機能

- **メモ（Memos）**：テキストごとに作れる自分用のノートです。見出し、箇条書き、リンクが使え、本文の横に並べて開けます。書き出しには、含めるように指定しないかぎり入りません。本文の上の **+ Add → New Memo** で作成します。
- **右サイドバーを一つに統合**：辞書（Dictionary）、AI、注（Notes）をタブで切り替えます。
- **辞書の並べ替え**：ドラッグして好きな順番にできます。
- **外部の AI を使った抽出と取り込み**（File → Extract and Import with External AI…）：PDF とアプリが用意する指示文を Claude、ChatGPT、Gemini などの AI に渡し、できあがったファイルを取り込みます。取り込む前に内容を確認できます。API キーは不要です。
- ふりがな付きの語に続く訓点（返り点・送り仮名）、割注の中のハイライトと注、同じ語への複数の注に対応しました。

> **ライブラリフォルダを共有している方へ**：メモに対応していないバージョン（1.1.6 より前の Windows 版と、1.2.0 以前の Mac 版）でテキストを保存すると、そのテキストのメモが消えます。共有ライブラリにメモがある場合は、編集する全員が先にアプリを更新してください。

### 読解と編集
- **縦書き・横書き** 表示。文字の大きさも調整できます。
- **1 テキストにつき 3 層：原文 → 書き下し（任意）→ 英訳。** 本文は「。」で自動的に文ごとに区切られ、各層の対応が保たれます。
- **センテンスエディタ**：1 文ずつ、すべての層をまとめて編集できます。「‹ Prev / Next ›」ボタンで前後の文へ移動します。独立したウィンドウで開くことも、画面の下や左に固定することもできます。
- **ふりがな**：`漢字（よみ）` と入力します。読みのかかる範囲を指定するには `｜親文字（よみ）` とします。ふりがなは常に表示・マウスを重ねたときだけ表示・非表示から選べます。
- 訓の候補 `[[訓1|訓2]]`、校異 `{{本文|校異}}`、割注、訓点（返り点・送り仮名。白文表示も可能）。
- 4 色の **ハイライト**、学術的な **注（Notes）**（書き出し時に脚注になります）、自分用の **コメント**。

### ライブラリ
- **ライブラリ → フォルダ → テキスト → 添付ファイル** の階層で整理できます。ドラッグ＆ドロップや右クリックメニューに対応しています。
- **ライブラリフォルダ（任意）**：ライブラリ全体を、指定したフォルダ（Dropbox、OneDrive、iCloud の中など）に普通の Markdown ファイルとして保存できます。Windows 版と Mac 版は同じ形式を使うので、同じライブラリフォルダをどちらでも開けます。

### 添付ファイル：画像・PDF・スキャン
- 写本や刊本のスキャンなど、PDF や画像を各テキストに添付できます。
- 翻刻の横に並べて閲覧できます。拡大縮小、回転、右開き・左開き、見開き表示に対応しています。
- **切り出し OCR**：スキャン上で 1 文字や短い 1 行を枠で囲むと、オフラインで読み取ります。NDL古典籍OCR-Lite のモデルを内蔵しています。Mac 版では、ページ全体の OCR と SakanaAI/Metom の 1 文字モデルも使えます。

### 辞書
- お手持ちの **MDict 辞書**（`.mdx` / `.mdd`）を使えます。辞書はアプリに含まれていないので、設定で辞書の入っているフォルダを追加してください。
- 語を選択して **Ctrl+D**（Mac は **⌘D**）を押すとすぐに引けます。辞書パネルを開いて検索することもできます。検索時には旧字・異体字や仮名の違いを吸収します。

### AI（任意）
- **Google Gemini、Anthropic Claude、OpenAI、OpenRouter、DeepSeek、xAI Grok** と、**Ollama** などのOpenAI 互換ローカルモデルに対応しています。ご自身の API キーを使い、キーはパソコン内に安全に保存されます（Windows は Windows による暗号化、Mac はキーチェーン）。
- **PDF からの本文抽出**：スキャンまたはデジタルの PDF のページを原文として書き起こします。
- **AI Draft**：表示中の文の書き下しや英訳の下書きを作ります。
- **AI エージェント** パネル：テキストについて質問したり、修正を依頼したりできます。提案された修正はすべて修正前・修正後を見比べてから採用でき、1 回の実行で行われた修正はまとめて 1 クリックで取り消せます。
- **Claude Code** や **Antigravity** のコマンドラインツールをインストールしてサインイン済みなら、API キーの代わりにそれらを使えます（Windows 版では **Codex** も使えます）。

### 書き出しとバックアップ
- **Word（.docx）**（注は脚注として出力）と **Markdown（.md）**。
- **完全バックアップ（.json）**。復元したり、別のライブラリに統合したりできます。

## 基本的な使い方

アプリのメニューやボタンは英語表記です。以下では、メニュー名を英語のまま示します。

1. **新しいテキスト**：File → New Text…（Ctrl+N）。原文を貼り付けるか入力します。
2. **スキャンを添付**：File → Attach / Manage Attachments…（Ctrl+Alt+O）。Ctrl+4 で表示します。
3. **センテンスエディタで 1 文ずつ** 書き下しと英訳を加えていきます。
4. **語を引く**：Ctrl+D。先に設定（Ctrl+,）で辞書を追加しておいてください。
5. **Word に書き出す**：Ctrl+Shift+E。**完全バックアップ** もときどき Ctrl+S で保存しておきましょう。

Mac では Ctrl の代わりに ⌘、Alt の代わりに ⌥ を使います。

### 便利なショートカット

| Windows | Mac | |
|---|---|---|
| Ctrl+1 / Ctrl+2 | ⌘1 / ⌘2 | 原文 / 書き下しを表示 |
| Ctrl+3 | ⌘3 | 英訳パネル |
| Ctrl+4 | ⌘4 | 添付ファイルビューア |
| Ctrl+D | ⌘D | 選択した語を辞書で引く |
| Ctrl+Alt+D | ⌥⌘D | 辞書パネル |
| Ctrl+Alt+A | ⌥⌘A | AI エージェントパネル |
| Ctrl+Shift+P | ⇧⌘P | AI で PDF から本文を抽出 |
| Ctrl+Alt+↑ / ↓ | ⌥⌘↑ / ↓ | センテンスエディタで前 / 次の文へ |
| Ctrl+= / Ctrl+- / Ctrl+0 | ⌘= / ⌘- / ⌘0 | 文字を大きく / 小さく / 元に戻す |
| Ctrl+, | ⌘, | 設定 |

## データについて

- テキストと設定はご自分のパソコンに保存されます。
  - Windows：`%APPDATA%\Classical Japanese Workbench`（File → Show Data Folder in Explorer で開けます）
  - Mac：`~/Library/Application Support/ClassicalJapaneseWorkbench`
- アプリを更新・アンインストールしても、これらが削除されることはありません。
- AI 機能を使わない限り、どこにもデータは送信されません。AI 機能を使った場合も、送信されるのは選んだ AIサービスに送ったテキストだけです。

## 更新

- アプリは起動時と **Help → Check for Updates…**（Mac ではアプリケーションメニュー内）で更新を確認します。
- インストールの前に確認を求めます：**Update and Restart**（更新して再起動）、**Later**（後で）、**Skip This Version**（このバージョンをスキップ）。
- 1.1.6 より前の Windows 版は、[一度だけ手動での更新](#以前の-windows-版からの更新)が必要です。
- すべての更新にはデジタル署名が付いており、署名と一致しないダウンロードはアプリが拒否します。

## 引用のしかた

研究に役立った場合は、たとえば次のように引用してください。

> Classical Japanese Workbench (version X.Y.Z) [Computer software]. 2026.
> https://github.com/xxbroger/classical-japanese-workbench-releases

バージョンは Help → About（Mac ではアプリケーションメニュー内）で確認できます。

## ライセンスとクレジット

© 2026 the author of Classical Japanese Workbench. [MIT ライセンス](LICENSE)のオープンソースソフトウェアです。

- 著作権表示とライセンス文を残すかぎり、**だれでも自由に利用・複製・改変・再配布できます**。研究・教育・出版を含め、用途の制限はありません。
- ソースコードは公開されています：[Mac 版](https://github.com/xxbroger/classical-japanese-workbench) ・ [Windows 版と共通の画面部分](https://github.com/xxbroger/classical-japanese-workbench-web)
- アプリで作成した翻刻・翻訳・注などはあなたのものです。
- アプリにはほかの方々が作った部品が含まれており、それぞれのライセンスに従って使用しています。また、サンプルテキストの翻刻・訓読・翻訳は CC BY-SA 4.0 です。[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)（英語。アプリ内では Help → License and Credits、Mac ではアプリケーションメニュー内）をご覧ください。

## 困ったときは

表示されたメッセージのスクリーンショットを、このアプリを紹介してくれた人に送ってください。そのほかのご連絡は [issue](https://github.com/xxbroger/classical-japanese-workbench-releases/issues) からお願いします。
