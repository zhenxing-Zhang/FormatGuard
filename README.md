<div align="center">

<img src="assets/logo.png" alt="FormatGuard" width="112" height="112" />

# FormatGuard (`格审`)

**100% Pure-Offline, Local-Only Word / WPS Document Format Auditor, Live Embedded Track-Changes & Lossless Repair Workbench**

### 🌐 **English** ｜ **[简体中文](README_ZH.md)**

**Version: `v1.0.0`** · **Part of [GuardShelf (`格盾工具架`)](https://zhenxing-zhang.github.io/)** · **Zero Cloud / Zero AI Hallucinations** · **No Python Required** · **Windows 7 (32-bit) – Windows 11 (64-bit)**

🌐 **[Official Website (`GuardShelf`)](https://zhenxing-zhang.github.io/)** ｜ 📘 **[English User Manual](docs/USER_MANUAL_EN.md)** ｜ 📖 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)** ｜ 🎬 **[Bilingual Video Script & SRT Subtitles](docs/video/VIDEO_SCRIPT_BILINGUAL.md)** ｜ ⬇️ **[Download from Releases](../../releases/latest)** ｜ 📜 **[License](LICENSE.txt)**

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
| **Windows 10 / 11 (64-bit Native)** | Windows 10 (1809+) / Windows 11 64-bit | 24.27 MB | `68E793C6A1B3AB898951B5A5B920CA0B26C732401C77C3267D6065132EDB1AD2` | [Download on Releases](../../releases/latest) |
| **Windows 7 32-bit Universal** | **Windows 7 SP1 (32/64-bit)**, Win8, Win10, Win11 | 16.40 MB | `70187513363213EFCB35CD2FCBC11E54AE45A661D67A4877D6DF4CDD8952B925` | [Download on Releases](../../releases/latest) |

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

## 4. Why Direct OOXML Editing Beats Cloud AI Formatting (Zero Hallucinations)

Modern `.docx` files follow the open international **OOXML (ISO/IEC 29500)** standard (`ZIP + XML`). FormatGuard edits XML formatting attributes directly (or automates your local Word/WPS via official COM interfaces) rather than sending text through a generative LLM:

| Dimension | FormatGuard (Deterministic Local XML Engine) | Typical Cloud AI / LLM Formatting Tools |
| :--- | :--- | :--- |
| **Privacy & Network** | **100% pure-offline core** — zero cloud uploads, works with the network unplugged | Typically requires uploading entire manuscripts to remote cloud servers |
| **Zero AI Hallucinations** | Touches only XML style/font/spacing nodes — **never rewrites prose, drops clauses, or alters numbers** | Re-generating document text risks silent paraphrasing, dropped lines, or invented data |
| **Equations & Tables** | Preserves native OMML, MathType OLE (with auto-numbers), legacy `EQ` fields & nested form tables | Frequently corrupts MathType OLE objects or breaks complex merged tables |
| **Auditability & Undo** | Every change appears as native Word/WPS Track Changes with reason balloons, group/item undo & `Ctrl+Z` | Black-box full-document output that is slow and error-prone to verify line by line |
| **Update & Feedback Control** | **Zero background traffic** — `Check for Updates` and `Feedback` run strictly on explicit manual click | Often requires account login, cloud telemetry, or recurring subscriptions |

---

## 5. Core Highlights

- **100% Pure-Offline & Privacy-First**: Runs entirely locally with zero cloud APIs, zero document uploads, and zero background network calls — safe for offline workstations and everyday offices alike.
- **Live Embedded Microsoft Word / WPS + Zero Zombie Processes**: ~260ms response per live fix inside real Word/WPS; built-in **Win32 Job Object** guard automatically saves and cleanly terminates any FormatGuard-spawned Office instance on exit.
- **Six-Dimension Precision Auditing**: Strict font & `0.5 pt` size matching (separate CJK / Latin slots, protects equations & super/subscripts), L1–L5 headings, spacing & fake-indent cleanup, **physical blank-line removal in body paragraphs & table cells**, three-line/grid tables & captions, **smart penetration of large form-container cells** (proposal/mid-term/grant forms), and **full-stack equation auditing** (Word/WPS OMML, MathType/WPS OLE with `MACROBUTTON` auto-numbering, Word `#(1)` numbering, legacy `{ EQ ... }` fields, optional missing-number alerts, and 4-layer offline formula-image vs. real-figure classification with manual gray-zone confirmation).
- **Bilingual UI (`EN / 中文`), 4 Metro Themes & Strictly Opt-In Update Check**: Instant language switch across UI, tooltips, rule cards, and diagnostics; resizable & collapsible Review Pane; strictly manual-click `Check for Updates` inside **`About / Feedback`** linked to the **[GuardShelf Official Hub](https://zhenxing-zhang.github.io/)**.

---

## 6. FAQ

- **Why does Windows SmartScreen show *"Windows protected your PC"*?**  
  FormatGuard is distributed as independent freeware without a commercial EV code-signing certificate. After verifying the SHA-256 checksum above, click **"More info" → "Run anyway"** (you can even disconnect your network before launching to verify its offline execution).
- **How do I check for newer versions or submit feedback?**  
  Click **`About / Feedback`** in the top-right bar. Core auditing makes zero network requests; only when you explicitly click **`Check for Updates`** (read-only manifest check with one-click browser jump to **[GuardShelf](https://zhenxing-zhang.github.io/#download)**) or **`Send to Developer Email`** will it touch the network. Offline PCs can use one-click Copy / Export `.txt`, or visit [Issues](../../issues) from a connected device.
