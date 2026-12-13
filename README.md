<div align="center">

<img src="assets/logo.png" alt="FormatGuard" width="112" height="112" />

# FormatGuard (`格审`)

**100% Pure-Offline, Local-Only Word / WPS Document Format Auditor, Live Embedded Track-Changes & Lossless Repair Workbench**

### 🌐 **English** ｜ **[简体中文](README_ZH.md)**

**Version: `v1.0.0`** · **Zero Cloud / Zero Uploads / Zero AI Hallucinations** · **No Python Required** · **Strictly Read-Only Originals** · **Windows 7 (32-bit) – Windows 11 (64-bit)**

📘 **[English User Manual](docs/USER_MANUAL_EN.md)** ｜ 📖 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)** ｜ 🎬 **[Bilingual Video Script & SRT Subtitles](docs/video/VIDEO_SCRIPT_BILINGUAL.md)** ｜ ⬇️ **[Download from Releases](../../releases/latest)** ｜ 📜 **[License](LICENSE.txt)**

</div>

---

> **Why FormatGuard?**  
> Long technical reports, theses, and formal Word/WPS documents often cannot be uploaded to cloud tools or online AI services, and many workstations operate completely offline. **FormatGuard** runs on a **100% deterministic local OOXML rule engine** — zero internet access, zero cloud uploads, and zero unintended text modifications. Unzip and run directly to audit formatting, apply live embedded Track Changes, and export spotless final documents while keeping your original files untouched.

> **Distribution Notice**: This repository is the official binary release hub, bilingual user documentation, and issue tracker for **FormatGuard (`格审`)** (**portable executables only; source code is not published**). Free for personal, academic, research, and daily office use under [LICENSE.txt](LICENSE.txt) and [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

---

## 1. Live Demo Preview & Full Walkthrough Video

<div align="center">

![FormatGuard Animated Workflow Preview](assets/demo_preview.gif)

🎬 **Full `04:37` 1080p Step-by-Step Walkthrough Video (Pure English UI + Real Embedded Word + Spoken English Voiceover + Bilingual EN/ZH Subtitles, 8.40 MB)**: Download `FormatGuard_Demo_Tutorial_1080p_Bilingual.mp4` from **[Releases](../../releases/latest)**  
📄 Matching Bilingual Script & `.srt` Subtitles: [VIDEO_SCRIPT_BILINGUAL.md](docs/video/VIDEO_SCRIPT_BILINGUAL.md) ｜ [Bilingual SRT](docs/video/demo_subtitles_bilingual.srt) ｜ [EN CC](docs/video/demo_subtitles_en.srt) ｜ [中文 CC](docs/video/demo_subtitles_zh.srt)

</div>

### Real-Machine HD Screenshots (100% Unretouched, Synthetic Demo Report)

| Global Audit · 6-Color Precision Markers & Batch Fix | Live Embedded Microsoft Word Track Changes (~260ms Sync) |
| :---: | :---: |
| ![FormatGuard English Global Audit Workbench](assets/screenshots_en/en_01_workbench_global.png) | ![Live Embedded Microsoft Word Track Changes](assets/screenshots_en/en_06_embedded_live_word.png) |

| "Finish Review" · Flexible Multi-Version Deliverables | Standalone Mode · Live Redline Balloons & Item Undo |
| :---: | :---: |
| ![Finish Review Multi-Version Export Modal](assets/screenshots_en/en_03_finish_review_modal.png) | ![Standalone Repaired Workbench with Revision Balloons](assets/screenshots_en/en_02_workbench_detail_repaired.png) |

<details>
<summary>Click to view more screenshots: Lightweight Rule Card &amp; Template Dropdown</summary>

| Lightweight Rule Card · Strictly Aligned with Word Options | Multi-Source Template Library & Import Menu |
| :---: | :---: |
| ![Lightweight Rule Card](assets/screenshots_en/en_04_rule_card.png) | ![Template Import Dropdown](assets/screenshots_en/en_00b_template_menu.png) |

</details>

---

## 2. Quick Download (`v1.0.0` Dual-Architecture Builds)

Both packages offer **100% identical features** — portable, no Python installation required:

| Edition | Supported Windows Versions | Size | SHA-256 Checksum | Download |
| :--- | :--- | :---: | :--- | :--- |
| **Windows 10 / 11 (64-bit Native)** | Windows 10 (1809+) / Windows 11 64-bit | 24.18 MB | `6D52BED6144C164BE43B96424B18B7E8B1A02B12147ACD77E15405AB0A2C1ACD` | [Download on Releases](../../releases/latest) |
| **Windows 7 32-bit Universal** | **Windows 7 SP1 (32/64-bit)**, Win8, Win10, Win11 | 16.31 MB | `9C41F978EAA2D14210B27C19DA8FA741AB7FAACF05AF5F329DA8C8F64DF7B252` | [Download on Releases](../../releases/latest) |

> **Verify Archive Integrity (PowerShell)**:
> ```powershell
> Get-FileHash .\FormatGuard_Win10_Win11_x64.zip -Algorithm SHA256
> ```
> Confirm the hash matches the table above and [SHA256SUMS.txt](SHA256SUMS.txt).

---

## 3. 30-Second Quickstart

1. **Extract & Launch**: Unzip the full archive to any local folder (e.g., `D:\FormatGuard\`) and double-click **`格审_FormatGuard.exe`** (click **`EN`** in the top-right bar to switch the entire interface into English; double-click **`创建桌面快捷方式.vbs`** to add a desktop shortcut).
2. **Choose or Import a Template**: Select a built-in preset (English Academic / Technical Report, Chinese Thesis, Engineering Report, or Official Standard GB/T 9704), or click **`Templates ▾`** to import your organization's `.docx / .dotx / .doc / .wps` sample or paste written style guidelines.
3. **Audit & Repair Live**: Drag and drop your `.docx / .doc / .wps` draft for instant 6-color precision diagnostics. Click **`Embed Word/WPS ▾`** to embed a live Microsoft Word or WPS window on the left with native Track Changes (~260ms per fix), plus **group undo, single-item undo, and multi-step `Ctrl+Z`**.
4. **Export Clean & Tracked Deliverables**: Click **`✓ Finish`** at the bottom-right to pick any combination of **Highlighted Tracked Copy** (strips all unfixed highlights, keeping emerald markers + native Word redlines + comment balloons ONLY on approved fixes) and **Spotless Clean Final** (zero shading, zero redlines, ready to submit). **Your original file stays 100% read-only.**

👉 For detailed walkthroughs, Windows 7 offline prerequisites, and 6-color legend, see the **[English User Manual](docs/USER_MANUAL_EN.md)** (or **[中文完整使用手册](docs/USER_MANUAL_ZH.md)**).

---

## 4. Core Highlights

- **100% Pure-Offline & Privacy-First**: Runs entirely locally with zero cloud APIs, zero document uploads, and zero telemetry — safe for offline workstations and everyday offices alike.
- **Live Embedded Microsoft Word / WPS + Zero Zombie Processes**: ~260ms response per live fix inside real Word/WPS; built-in **Win32 Job Object** guard automatically saves and cleanly terminates any FormatGuard-spawned Office instance on exit.
- **Six-Dimension Precision Auditing**: Strict font & `0.5 pt` size matching (separate CJK / Latin slots, protects equations & super/subscripts), L1–L5 headings, spacing & fake-indent cleanup, **physical blank-line removal in body paragraphs & table cells**, three-line/grid tables & captions, **smart penetration of large form-container cells** (proposal/mid-term/grant forms), and **full-stack equation auditing** (Word/WPS OMML, MathType/WPS OLE with `MACROBUTTON` auto-numbering, Word `#(1)` numbering, legacy `{ EQ ... }` fields, optional missing-number alerts, and 4-layer offline formula-image vs. real-figure classification with manual gray-zone confirmation).
- **Bilingual UI (`EN / 中文`) & 4 Serious Metro Themes**: Instant language switch across UI, tooltips, rule cards, and diagnostics; resizable & collapsible Review Pane; 4 clutter-free themes (Microsoft Blue, Soft Sage Green, Minimal Light, Nokia Dark).

---

## 5. FAQ

- **Why does Windows SmartScreen show *"Windows protected your PC"*?**  
  FormatGuard is distributed as independent freeware without a commercial EV code-signing certificate. After verifying the SHA-256 checksum above, click **"More info" → "Run anyway"** (you can even disconnect your network before launching to verify its offline execution).
- **How do I report a bug or request a feature?**  
  Click **`Feedback`** in the top-right bar (one-click submission when online, or one-click Copy / Export `.txt` when offline — strictly sanitized with zero file paths or document text), or open an issue in [Issues](../../issues).
