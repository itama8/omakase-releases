<p align="center">
  <img src="assets/omakase-logo.png" alt="Omakase" width="128" height="128">
</p>

<h1 align="center">Omakase</h1>

<p align="center">
  <b>Think at the cursor.</b><br>
  Local Markdown notes · PDFs and web pages beside the note · tables that calculate · optional AI
</p>

<p align="center">
  <a href="https://github.com/itama8/omakase-releases/releases/tag/v0.1.0-test.78"><b>Download</b></a> ·
  <a href="https://omakase.wait-list.workers.dev">Website</a> ·
  <a href="#first-five-minutes">First five minutes</a> ·
  <a href="https://github.com/itama8/omakase-releases/issues/new/choose">Report an issue</a>
</p>

---

Omakase is a note editor for people who write while pulling from sources: tender documents, standards, site reports, research. The note stays at the centre. You open a PDF beside it, snip a clause with its citation, drop it into a table, and keep going without leaving the keyboard.

AI is optional. Omakase is a complete editor without it. When you do use **Sushi**, its AI assistant, it works on something you pointed at, such as a selection or a table, and shows you the change before anything lands. One `Ctrl+Z` takes it back.

> **Early test build.** Expect rough edges and changes between versions. Keep your own backup of notes that matter.

## Install

Open [**Releases**](https://github.com/itama8/omakase-releases/releases) and download from the newest `v0.1.0-test.*` release (currently [**Test.78 (`v0.1.0-test.78`)**](https://github.com/itama8/omakase-releases/releases/tag/v0.1.0-test.78), available for Windows x64, macOS Apple Silicon, and Linux x64).

These builds are **not code-signed yet**, so your system will warn you the first time. Expand your platform for the fix.

<details>
<summary><b>Windows x64</b> (<code>…-windows-x64-setup.exe</code>): SmartScreen says <i>"Windows protected your PC"</i></summary>

<br>

1. Download `Omakase-…-windows-x64-setup.exe` and open it.
2. On the blue **Windows protected your PC** screen, click **More info**, then **Run anyway**.
3. Follow the installer. Omakase then appears in the Start menu.

If Windows still refuses to open it: right-click the `.exe` → **Properties** → tick **Unblock** → **Apply**, then open it again.

The installed app checks for test updates and can install them for you. To check manually, run **Check for Updates** in the launcher and then **Restart to Update** once downloaded.

</details>

<details>
<summary><b>macOS, Apple Silicon only</b> (<code>…-macos-arm64.dmg</code>): <i>"Omakase is damaged"</i> or <i>"cannot be opened"</i></summary>

<br>

1. Download the `.dmg` (or `.zip`) and drag **Omakase** into **Applications**.
2. In Applications, Control-click **Omakase** → **Open** → **Open**.

If macOS says the app is damaged or won't offer **Open**, run this in **Terminal**:

```bash
xattr -dr com.apple.quarantine "/Applications/Omakase.app"
codesign --force --deep --sign - "/Applications/Omakase.app"
open "/Applications/Omakase.app"
```

This removes the download quarantine and signs your local copy. It is only for a file you downloaded from this page. Intel Macs are not supported yet. When an update is available, the app opens this Releases page so you can install it by hand.

</details>

<details>
<summary><b>Linux x64</b> (<code>…-linux-x86_64.AppImage</code>): won't start until it is executable, and may need FUSE</summary>

<br>

```bash
chmod +x Omakase-*.AppImage
./Omakase-*.AppImage
```

If it fails with a FUSE error, install FUSE 2: `sudo apt install libfuse2` on Ubuntu 22.04 or Debian, `libfuse2t64` on Ubuntu 24.04 and later, or your distribution's equivalent. The AppImage can update itself in the app via **Check for Updates** and **Restart to Update**.

</details>

The first launch can take a few seconds longer than later ones. That is normal.

<details>
<summary><b>Verify a download (optional)</b>: check SHA-256 against <code>SHA256SUMS-*.txt</code></summary>

<br>

Compare the hash of the file you downloaded with the matching `SHA256SUMS-*.txt` in the same release:

- **Windows (PowerShell):** `Get-FileHash .\Omakase-*.exe -Algorithm SHA256`
- **macOS:** `shasum -a 256 Omakase-*.dmg`
- **Linux:** `sha256sum Omakase-*.AppImage`

</details>

<sub>Each release also contains <code>SHA256SUMS-*</code> and <code>BUILD-INFO-*</code> files for checking downloads. You can ignore them, along with the <code>.yml</code> and <code>.blockmap</code> files, which the updater uses.</sub>

## What you can do

- **Write in plain local Markdown** — Notes autosave to disk. Switch between note tabs or opt into tiled **Fluid layout** (**Help & Settings → Layout**) to keep notes and sources side by side.
- **Search and organize** — Search across your vault and linked folders (`Ctrl+Shift+F`) with title ranking and tag filtering, or browse files in **Library** and **Inbox** (including receiving files from your phone with LocalSend).
- **Read and cite sources** — Open PDFs or the built-in Browser beside your note. Search, highlight, and snip PDF passages or figures with click-to-jump citations.
- **Tables, charts & calculations** — Edit Markdown tables inline, build charts, and run live calculations in **Math Workbooks** (`calc` blocks).
- **Export & capture** — Export notes to PDF, Word, Engineering Report PDF (with chapter/annexure numbering, table of contents, and lists of tables and figures), or LaTeX. Copy redacted app screenshots with **View: Capture**.
- **Dictate locally** — Record speech locally (`Ctrl+Shift+D`), review or rerecord parts of the draft, and insert it into your note or send it to Sushi.

## First five minutes

| Do this | To |
| --- | --- |
| `Ctrl+N` | Start a note. It autosaves as a plain Markdown file. |
| Select text, then use the toolbar | Format without writing Markdown. |
| `Ctrl+L` | Open the launcher. Every action is listed here, so you never need to memorise one. |
| `Ctrl+Shift+F` | Search across your vault and linked folders by text or tag. |
| Hold `Alt` | See the X-ray: hints for what you can do right now. |
| Drag a PDF into the window | Open it beside your note. `Ctrl+F` searches it; **Snip PDF Region** copies and cites a passage. |
| `Ctrl+Z` | Undo anything, including an AI change. |

On macOS, use `Cmd` for `Ctrl` and `Option` for `Alt`. For a guided introduction, run **Start Interactive Guide** from the launcher. You can customize any shortcut in **Help & Settings → Keyboard shortcuts**.

## Turning on Sushi (optional)

Sushi needs an AI provider account. A free [Google AI Studio key](https://aistudio.google.com/apikey) is the simplest start.

1. In the launcher (`Ctrl+L`), run **Manage Sushi Provider**, pick a provider (for example **Google**), and choose **Set key** or **Login**.
2. Run **Choose Sushi Model** and pick a model.
3. Select some text, right-click, and choose **Ask Sushi** (or hold `w` and tap `d`, `d` at the cursor).

Requests go directly from your computer to the provider you chose, under that provider's terms and pricing. Never paste a key into a note, an issue, or a screenshot.

## Feedback

[Open an issue](https://github.com/itama8/omakase-releases/issues/new/choose) with your platform, the version (for example `0.1.0-test.78`, shown in **Help & Settings**), and the steps that cause the problem. **Do not attach API keys or private notes.**

This repository holds release binaries only, not the source. Releases are never replaced: a fix ships as a new version.
