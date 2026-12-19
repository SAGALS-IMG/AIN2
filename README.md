# AILab Note 2.0 (AIN2)

[日本語版 README はこちら (README_JA.md)](./README_JA.md)

**AILab Note 2.0 (AIN2)** is a lightweight, extensible desktop electronic laboratory notebook (ELN) designed for experimental researchers—especially in synchrotron radiation imaging, X-ray CT, and materials/biomedical sciences.

Built with **Python**, **FastAPI**, and **pywebview**, AIN2 runs locally with fast HTML-based daily logs, seamless **ImageJ / Fiji** integration, inline scientific calculations, and a modular **Add-in** architecture for Telegram field logging and local LLM/RAG assistance.

---

## ✨ Key Features

- **Daily Lab Logs & Auto-Backup:** Rich HTML-based daily experiment logs with automatic `.tmp`/`.bak` protection and incremental folder backup on exit.
- **ImageJ / Fiji Integration:** Send images directly between your lab notebook and ImageJ/Fiji for immediate image processing and annotation.
- **Image Overlay & Inline Calculator:** Draw annotations directly onto experimental images (`ain_canvas.js`), use inline expression evaluation, or open dedicated Memorandum and Calculator sub-windows.
- **Synchrotron Beamline Utilities:** Built-in ring current OCR and beamline status monitoring presets (`SAGA-LS`, `PF`, `PF AR`, `SPring-8`).
- **Bilingual UI (EN / JP):** Instant switching between English and Japanese interfaces.
- **Modular Add-in System (`Addins/`):** Easily add, remove, or customize independent plugins:
  - `01_links`: Quick-access bookmark manager for beamline and reference URLs.
  - `02_protocol_manager`: Reusable templates for standard experimental protocols.
  - `03_cop_telegram`: Sync field notes and photos directly from a Telegram bot.
  - `04_eli_assistant`: Local LLM & RAG-powered experimental assistant ("Eli") for log formatting and past-experiment search.

---

## 📁 Directory Structure

```text
AIN2/
├── main.py                  # Application entry point & pywebview window manager
├── AIN2_Manual_en.pdf       # User Manual & Add-in Developer Guide (English)
├── AIN2_Manual_JP.pdf       # User Manual & Add-in Developer Guide (Japanese)
├── core/                    # Core configuration, window state & add-in loader
├── routers/                 # FastAPI endpoints (logs, ImageJ/Fiji bridge, beamline tools)
├── templates/               # HTML templates (main log, memorandum, calculator)
├── static/                  # CSS, icons, and frontend JS engines (i18n, calc, canvas)
├── Addins/                  # Independent plug-and-play extensions
├── install_mac.sh           # Automated setup script for macOS
├── install_win.bat          # Automated setup script for Windows
└── requirements.txt         # Python dependencies
```

---

## 🚀 Installation & Quick Start

### Prerequisites
- Python 3.10 or 3.11 (Miniforge / Miniconda recommended; the setup scripts can install Miniforge automatically if not found)
- *(Optional)* [Fiji / ImageJ](https://fiji.sc/) for image analysis integration
- *(Optional)* Tesseract OCR (`brew install tesseract` on macOS) for storage ring current reading

### macOS
1. Clone this repository:
   ```bash
   git clone https://github.com/SAGALS-IMG/AIN2.git
   cd AIN2
   ```
2. Run the automated installer (creates the `ain2` Conda environment and a Desktop shortcut):
   ```bash
   bash install_mac.sh
   ```
   Or install dependencies manually and launch:
   ```bash
   pip install -r requirements.txt
   python main.py
   ```

### Windows 11
1. Clone this repository:
   ```bash
   git clone https://github.com/SAGALS-IMG/AIN2.git
   cd AIN2
   ```
2. Double-click `install_win.bat` (or run it in Command Prompt) to set up the environment and create a Desktop shortcut, or install manually:
   ```bash
   pip install -r requirements.txt
   python main.py
   ```

---

## 📖 Documentation

- **English Manual:** [`AIN2_Manual_en.pdf`](./AIN2_Manual_en.pdf)
- **Japanese Manual:** [`AIN2_Manual_JP.pdf`](./AIN2_Manual_JP.pdf) (also accessible via the **Help / About** menu inside the app)
- **Add-in Development:** Each folder inside `Addins/` contains a `manifest.json`, optional `router.py`, and `window.html`. See Chapter 6 of the manual for plugin specifications.

---
## Feedback & Contributions

Feedback, questions, and bug reports are always welcome! Please feel free to open an issue in **GitHub Issues** to share your thoughts or report any problems.

Please note that due to the maintainer's development workflow, **this repository does not accept Pull Requests (code contributions)**. You are, however, free to fork the repository and modify the code for your own use under the terms of the Apache License 2.0.

---
## 📄 License

This project is licensed under the **Apache License 2.0** — see the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 **SAGA Light Source (SAGA-LS)**  
Developed by **Akio Yoneyama** (SAGA-LS).

## v2.3.1 (2026-11-14)
- **Multi-Protocol Ring Current Acquisition / 蓄積リング電流取得の高度化**:
  - Added support for arbitrary facility additions alongside the fixed `SAGA-LS` default (`SAGA-LS` 基準固定 ＋ 任意施設の無制限追加に対応).
  - Supported direct JSON/text parsing (e.g., `NanoTerasu` `datafile.json`) in addition to image-based OCR (`NanoTerasu` 等のJSON/テキスト形式のデータ取得と画像OCRの自動判別に対応).
- **3-System Color Palettes / 3系統カラーパレットの実装**:
  - Added customizable color palettes and real-time toolbar indicators for Text (`A`), Highlight (`🖊`), and Callout Box (`▭`) borders/backgrounds (文字色・マーカー・ボックス色のカラーパレットとカーソル連動インジケーターを追加).
- **Account Avatar Badge / アカウント識別バッジ**:
  - Replaced the generic user icon with a color-coded initial badge for quick profile identification (アカウント頭文字と自動配色によるアバターバッジを導入).
- **Documentation / マニュアル更新**:
  - Updated JP/EN manuals to Version 2.3.1 (日英マニュアルを v2.3.1 に更新).

## v2.4.1 (2026-12-19)
- **Past Log Bookmark Tabs & Read-Only Viewer / 過去ログ自動しおりタブ & 閲覧専用別窓**:
  - Added automatic bookmark tabs (up to 5 recent dates) on the right edge of the editor for quick reference (`templates/bookmark_view.html`) (エディタ右端に過去ログを自動登録するしおりタブと、閲覧・コピー専用の独立サブウィンドウを追加).
  - Supported real-time bilingual (EN/JP) synchronization for the viewer title bar and headers (`BroadcastChannel` `ain_i18n_channel` / `ain_bookmark_channel`) (閲覧窓のタイトルバーやヘッダー表記も日英言語切り替えにリアルタイム連動).
- **Dual-Mode Exit Sync & Ghost Image Fix / 終了時同期のデュアルモード化（幽霊画像復活の防止）**:
  - Counted unique client IPs during a session: uses "Latest-wins" (`mtime`-based) for single-device sessions so deleted images/blocks stay deleted, and switches to "OR-merge" (hash-based) when 2+ devices connect to prevent data loss (起動中の接続台数を自動カウントし、1台のみなら最新優先で削除を反映、2台以上ならORマージで上書き消失を防止).
- **Editor & Image Annotation Fixes / エディタ・画像描画まわりの改善**:
  - Fixed the image selection/resize frame (`imageResizer`) to follow the image accurately during scrolling and window resizing (スクロールやウィンドウリサイズ時に画像選択枠がズレず追従するように修正).
  - Fixed the infinite confirmation dialog loop when canceling uncommitted canvas drawings (未確定の描画を Cancel した際にダイアログが繰り返し出る不具合を解消).
  - Restored editor left-margin padding and repositioned the calendar picker (エディタ左端の余白復元およびカレンダー表示位置の調整).
- **Enhanced Fiji / ImageJ Sync / Fiji連携の安定化**:
  - Updated `routers/imagej.py` to export the current `ImageProcessor` via `FileSaver` and atomic temp-file replacement so cropped/processed images sync accurately (Fiji側の同期保存を `FileSaver` ＋ 一時ファイル差し替えに変更し、Crop後のサイズ・内容を正確に反映).
- **Documentation / マニュアル更新**:
  - Updated JP/EN manuals (`AIN2_Manual_JP.pdf` / `AIN2_Manual_en.pdf`) to Version 2.4.1 (日英マニュアルを v2.4.1 に更新).