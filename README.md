# Classical Japanese Workbench

**English** | [日本語](README.ja.md)

A desktop app for reading, transcribing, annotating and translating premodern Japanese and kanbun texts.
It is free, runs on your own computer, and keeps your work in files you control. It works without an
internet connection, except for the optional AI features.

Available for **Windows** (10 and 11, 64-bit) and **Mac** (Apple Silicon, macOS 13 or later).

## Download

| | |
|---|---|
| **Windows** | **[Download the installer](https://github.com/xxbroger/classical-japanese-workbench-releases/releases/download/windows-latest/Classical-Japanese-Workbench-windows-setup.exe)**. This link always gives the newest Windows version. |
| **Mac** | **[Download the installer](https://github.com/xxbroger/classical-japanese-workbench-releases/releases/download/mac-latest/Classical-Japanese-Workbench-mac.dmg)**. If the app offers an update when you first open it, accept it: that gives you the newest version. |

> **Already using the Windows app, version 1.1.5 or older?** Please install the new version once by hand:
> *Update and Restart* closes those versions without updating them. See
> [Updating an older Windows version](#updating-an-older-windows-version).

Otherwise, you only download once. After that, the app checks for new versions by itself and asks before updating.
Always use these two links. The *Releases* list on this site also shows test builds (marked *Pre-release*), and the newest one for your computer isn't always at the top.

### Guides (Mac, PDF)

- **[Quick Start](https://github.com/xxbroger/classical-japanese-workbench-releases/blob/main/guides/Mac-Quick-Start.pdf)**: from download to your first translation in about 15 minutes (3 pages).
- **[Getting Started Guide](https://github.com/xxbroger/classical-japanese-workbench-releases/blob/main/guides/Mac-Getting-Started-Guide.pdf)**: every feature step by step, with pictures, and what to do if something goes wrong (22 pages).

### Installing on Windows

1. Double-click the downloaded `Classical-Japanese-Workbench-windows-setup.exe`.
2. Windows will probably say **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
   This warning appears for any program without a paid commercial certificate; it doesn't mean anything
   was found wrong with the file.
3. The app installs in a few seconds, for your user account only (no administrator password needed), and
   appears in the Start menu and on the desktop.

### Updating an older Windows version

This is needed once, for Windows versions before 1.1.6. You can see your version in Help → About. **Your work is
kept**: the installer replaces only the program, not your texts, notes, attachments or settings.

1. As a precaution, choose **File → Save Full Backup (.json)…** in the old version. (It covers texts and notes, not
   attachment files.)
2. Close the app. There is no need to uninstall it.
3. [Download the installer](https://github.com/xxbroger/classical-japanese-workbench-releases/releases/download/windows-latest/Classical-Japanese-Workbench-windows-setup.exe)
   and run it as described above.

From 1.1.6 on, updates install by themselves when you click *Update and Restart*.

### Installing on a Mac

1. Open the `.dmg` and drag **Classical Japanese Workbench** into **Applications**.
2. The app isn't from the App Store, so macOS blocks it the first time. To allow it, open **Terminal**
   (Applications → Utilities → Terminal), paste this line and press Return:

   ```
   xattr -dr com.apple.quarantine "/Applications/Classical Japanese Workbench.app"
   ```

   This removes the "downloaded from the internet" flag from the app and its OCR components. (Using
   System Settings → Privacy & Security → Open Anyway instead may open the app but leave the OCR tools
   blocked.)
3. Open the app from Applications. If it offers a newer version, click **Update and Restart**.

## What it does

### New in Windows 1.1.6 and Mac 1.2.5

- **Memos**: private pages of notes under a text, with headings, lists and links. They open beside the text, and are
  left out of exports unless you include them. To write one, click **+ Add → New Memo** above the text.
- **One right sidebar** with Dictionary, AI and Notes tabs.
- **Dictionary order**: drag your dictionaries into the order you want.
- **Extract and Import with External AI** (File menu): give a PDF and the app's instructions to Claude, ChatGPT,
  Gemini or another AI, then import the file it makes. You can check everything first. No API key is needed.
- Kunten (返り点, 送り仮名) next to words with furigana, highlights and notes inside 割注, and several notes on the
  same word.

> **Sharing a library folder?** Versions without memos delete them from a text when they save it. That means Windows
> versions before 1.1.6 and Mac 1.2.0 or older. If anyone keeps memos in a shared library, everyone who edits it should
> update first.

### Reading and editing
- **Vertical (縦書き) or horizontal (横書き)** display, with adjustable text sizes.
- **Three layers per text: 原文 → 書き下し (optional) → English translation.** Texts are split into
  sentences automatically at 。, and each sentence's layers stay aligned.
- **Sentence Editor**: work on one sentence at a time across all layers, with Prev / Next buttons. It can
  open in its own window or be docked at the bottom or left.
- **Furigana**: type `漢字（よみ）`. To mark where the reading starts, use `｜base（よみ）`.
  Furigana can be shown always, on hover, or not at all.
- Alternative kun readings `[[訓1|訓2]]`, textual variants `{{本文|校異}}`, warichu (割注) and kunten
  (返り点, 送り仮名, with a 白文 view).
- **Highlights** in four colours, scholarly **Notes** (exported as footnotes) and private **Comments**.

### Library
- Organise your work as **Libraries → Folders → Texts → Attachments**, with drag and drop and right-click
  menus.
- **Library folder (optional)**: keep the whole library as ordinary Markdown files in a folder you choose,
  for example inside Dropbox, OneDrive or iCloud. The Windows and Mac versions use the same folder format,
  so the same library folder opens in both.

### Attachments: scans, PDFs and images
- Attach PDFs and images (scans of manuscripts or printed editions) to each text.
- Read them beside your transcription: zoom, rotate, right-to-left (右開き) or left-to-right page turning,
  and two-page spreads.
- **Crop OCR**: drag a box around a character or a short line in a scan to have it read offline. The
  NDL古典籍OCR-Lite model is built in. The Mac version also offers full-page OCR and the SakanaAI/Metom
  single-character model.

### Dictionaries
- Use your own **MDict dictionaries** (`.mdx` / `.mdd`). Dictionaries are not included: add the folders
  where you keep them in Settings.
- Select a word and press **Ctrl+D** (Mac: **⌘D**) for a quick lookup, or open the full dictionary panel.
  Historical and variant kanji and kana are normalised when looking up.

### AI (optional)
- Works with **Google Gemini, Anthropic Claude, OpenAI, OpenRouter, DeepSeek, xAI Grok** and local
  OpenAI-compatible models such as **Ollama**. You use your own API key, which is stored securely on your
  computer (Windows: encrypted by Windows; Mac: Keychain).
- **Extract text from PDFs**: transcribe scanned or digital pages into 原文.
- **AI Draft**: draft 書き下し or English for the current sentence.
- **AI Agent** panel: ask questions about the text or request edits. Every proposed edit is shown as a
  before/after for you to accept, and all edits from one run can be undone with one click.
- If you have the **Claude Code** or **Antigravity** command-line tools installed and signed in, the app can
  use them instead of an API key (Windows can also use **Codex**).

### Export and backup
- **Word (.docx)** with notes as footnotes, and **Markdown (.md)**.
- **Full backup (.json)**, which can be restored or merged into another library.

## Basic use

1. **New text**: File → New Text… (Ctrl+N). Paste or type the 原文.
2. **Attach a scan**: File → Attach / Manage Attachments… (Ctrl+Alt+O), then show it with Ctrl+4.
3. **Work through the sentences** in the Sentence Editor, adding 書き下し and English.
4. **Look up words** with Ctrl+D; add dictionaries first in Settings (Ctrl+,).
5. **Export** to Word with Ctrl+Shift+E, and **save a full backup** now and then with Ctrl+S.

On a Mac, use ⌘ for Ctrl and ⌥ for Alt.

### Useful shortcuts

| Windows | Mac | |
|---|---|---|
| Ctrl+1 / Ctrl+2 | ⌘1 / ⌘2 | Show 原文 / 書き下し |
| Ctrl+3 | ⌘3 | English translation pane |
| Ctrl+4 | ⌘4 | Attachments viewer |
| Ctrl+D | ⌘D | Quick dictionary lookup of the selection |
| Ctrl+Alt+D | ⌥⌘D | Dictionary panel |
| Ctrl+Alt+A | ⌥⌘A | AI Agent panel |
| Ctrl+Shift+P | ⇧⌘P | Extract text from a PDF with AI |
| Ctrl+Alt+↑ / ↓ | ⌥⌘↑ / ↓ | Previous / next sentence in the Sentence Editor |
| Ctrl+= / Ctrl+- / Ctrl+0 | ⌘= / ⌘- / ⌘0 | Bigger / smaller / reset text size |
| Ctrl+, | ⌘, | Settings |

## Your data

- Your texts and settings stay on your computer:
  - Windows: `%APPDATA%\Classical Japanese Workbench` (File → Show Data Folder in Explorer)
  - Mac: `~/Library/Application Support/ClassicalJapaneseWorkbench`
- Updating or uninstalling the app never deletes them.
- Nothing is sent anywhere unless you use the AI features. Then only the text you send goes to the AI
  provider you chose.

## Updates

- The app checks for updates when it starts, and from **Help → Check for Updates…** (Mac: in the app
  menu).
- It asks before installing: **Update and Restart**, **Later** or **Skip This Version**.
- Windows versions before 1.1.6 have to be [updated by hand once](#updating-an-older-windows-version).
- Every update is digitally signed, and the app refuses any download that doesn't match the signature.

## How to cite

If the app helped your research, please cite it, for example:

> Classical Japanese Workbench (version X.Y.Z) [Computer software]. 2026.
> https://github.com/xxbroger/classical-japanese-workbench-releases

You'll find the version in Help → About (Mac: in the app menu).

## Licence and credits

© 2026 the author of Classical Japanese Workbench. Open source under the [MIT License](LICENSE).

- **Free to use, copy, change and share**, for any purpose, including research, teaching and publication,
  as long as the copyright notice and licence are kept.
- The source code is public: [Mac app](https://github.com/xxbroger/classical-japanese-workbench) ·
  [Windows app and shared interface](https://github.com/xxbroger/classical-japanese-workbench-web).
- The texts, translations and notes you create with it are yours.
- The app includes components by others, used under their own licences, and its sample texts'
  transcriptions and translations are under CC BY-SA 4.0: see [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt)
  (also in the app: Help → License and Credits; Mac: in the app menu).

## Problems?

Send a screenshot of the message to the person who shared the app with you. For anything else, open an [issue](https://github.com/xxbroger/classical-japanese-workbench-releases/issues).
