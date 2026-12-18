<div align="center">

<h1>Lumen</h1>

<p><strong>Ultra-fast, lightweight Raycast alternative for Windows 10/11 — written in Rust.</strong><br/>
Instant NTFS search, clipboard history, macOS emojis, local AI translator, and ShareX-compatible screenshot uploader in a native Frosted Glass UI.</p>

<p>
  <a href="https://github.com/kiddcell/Lumen-releases/releases/latest">
    <img src="https://img.shields.io/badge/Download-Lumen%20v1.0.0%20Setup-f2925e?style=for-the-badge&logo=windows&logoColor=0b0b0d" alt="Download Lumen v1.0.0" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-27272a?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Built%20with-Rust%20%2B%20Tauri%20v2-27272a?style=for-the-badge" alt="Rust + Tauri v2" />
  <img src="https://img.shields.io/badge/Mode-100%25%20Portable-27272a?style=for-the-badge" alt="100% Portable" />
</p>

<br/>

<img src="screenshots/01-search.png" alt="Lumen Search" width="880" />

</div>

---

## Download & Install

1. Download **`Lumen-Setup-1.0.0.exe`** from the [**Latest Release**](https://github.com/kiddcell/Lumen-releases/releases/latest).
2. Run the custom Frosted Glass installer and pick any folder (defaults to `%LOCALAPPDATA%\Lumen`, no admin rights required).
3. Press **`Win`** to open Lumen immediately.

> **100% Portable by Design:** Every application file, setting (`data\config.json`), clipboard database (`data\lumen.db`), WebView2 profile (`data\webview2\`), saved screenshot (`data\screenshots\`), and optional local Ollama AI model (`runtime\ollama\`) stays strictly inside your chosen installation directory. Move or copy the folder anywhere — nothing leaks into `%APPDATA%`.

<div align="center">
  <img src="screenshots/05-installer.png" alt="Lumen Custom Frosted Glass Installer" width="760" />
</div>

---

## Features

### Instant Search & Built-in Calculator (`Win`)
- **Complete `Win` key replacement** — cleanly intercepts Windows Start Menu, `Win+V`, `Win+.`, `Win+T`, and `Win+S`, and restores default Windows bindings automatically when Lumen exits.
- **Everything-speed NTFS MFT Indexing** — indexes hundreds of thousands of files across all selected drives in milliseconds.
- **Applications prioritized above Files**, Favorites pinned with accent stars, keyboard layout auto-correction (`EN ↔ RU`), and inline math / percentage / unit calculator.
- **Native Windows 11 GPU Frosted Acrylic Blur** running at your monitor's refresh rate (60/144/240 Hz) with zero outer drop shadow and zero CPU overhead.

### Clipboard History (`Win+V`)
- Full searchable history of text, code snippets, URLs, HEX colors (with live swatches), files, and images stored locally in SQLite (WAL).
- Pin important entries, filter by category, clear unpinned history in one click, and paste directly back into the previously active window.

<div align="center">
  <img src="screenshots/02-clipboard.png" alt="Lumen Clipboard History" width="820" />
</div>

### macOS Emoji Picker (`Win+.`)
- High-resolution 64px Apple emoji sprite sheet (360+ curated emojis) with instant English & Russian search and frequency sorting.

<div align="center">
  <img src="screenshots/03-emoji.png" alt="Lumen macOS Emoji Picker" width="820" />
</div>

### Local AI Translator (`Win+T`, optional)
- Real-time streaming translation (`EN ↔ RU ↔ ES`) with automatic language swap, style presets (**Natural / Slang / Formal**), and DeepL-style word alternatives with learned glossary memory.
- Disabled by default so Lumen stays feather-light on any PC. Enable in **Settings → Modules → Translator** to auto-download portable Ollama (`translategemma:4b` or `qwen2.5:3b`) strictly into `runtime\ollama\`, with automatic VRAM unloading after idle.
- *Recommended for AI Translator:* NVIDIA GPU with 6+ GB VRAM (also runs on CPU with 8+ GB RAM).

<div align="center">
  <img src="screenshots/04-translator.png" alt="Lumen Local AI Translator" width="820" />
</div>

### Screenshotter & Custom Server Uploader (`Win+S` / `Win+W`)
- Fast region, window, and fullscreen capture with instant copy-to-clipboard and local save.
- **ShareX `.sxcu` custom uploader support** — drop in your existing `.sxcu` config, test it directly in settings, auto-copy uploaded URLs into Clipboard History, or upload the latest clipboard image via `Win+W`.
- Rounded macOS-style toast notifications with animated progress and distortion-wave completion effect + custom sound alerts.

---

## Default Hotkeys

All hotkeys can be customized or disabled individually in **Settings → Hotkeys**.

| Action | Default Hotkey |
| --- | --- |
| Open / Close Search | `Win` (or `Alt+Space`) |
| Clipboard History | `Win+V` |
| macOS Emoji Picker | `Win+.` |
| Local AI Translator | `Win+T` |
| Capture Screenshot | `Win+S` |
| Upload Latest Clipboard Image | `Win+W` |
| Switch Tabs inside Lumen | `Tab` |
| Open Actions Menu | `Ctrl+K` |
| Open Settings | `Ctrl+,` |

---

## Portable Directory Layout

```text
Lumen/
├── lumen.exe                  # Main Rust + Tauri v2 binary
├── Uninstall Lumen.exe        # Clean uninstaller (restores Windows hotkeys)
├── data/
│   ├── config.json            # All user preferences
│   ├── lumen.db               # Clipboard history, frecency & glossary SQLite DB
│   ├── icons/                 # Extracted app icons cache
│   ├── clipboard_images/      # Captured clipboard images
│   ├── screenshots/           # Saved screenshots
│   ├── sounds/                # Toast notification sounds
│   └── webview2/              # Portable WebView2 profile
└── runtime/                   # Optional — created only if Local AI Translator is installed
    └── ollama/
        ├── ollama.exe
        └── models/
```

---

## Languages

Lumen and its installer natively support **English** (default), **Russian**, and **Spanish**.
