<div align="center">

<img src="assets/logo.png" alt="FormatGuard" width="112" height="112" />

# FormatGuard (`格审`)

**100% Pure-Offline, Local-Only Word / WPS Document Format Auditor, Live Embedded Track-Changes & Lossless Repair Workbench**

### 🌐 **English** ｜ **[简体中文](README_ZH.md)**

**Version: `v1.2.0`** · **Part of [GuardShelf (`格盾工具架`)](https://zhenxing-zhang.github.io/)** · **Zero Cloud / Zero AI Hallucinations** · **10,000+ Page Ready** · **Windows 7 (32-bit) – Windows 11 (64-bit)**

<p>
  <a href="https://apps.microsoft.com/detail/9NTL1MQ8FVW0">
    <img src="assets/badge_ms_store_en.svg" alt="Get it free from Microsoft Store" height="48" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/zhenxing-Zhang/FormatGuard/releases/download/v1.2.0/FormatGuard_Universal.zip">
    <img src="assets/badge_portable_en.svg" alt="Download Universal Portable ZIP (Win7-Win11)" height="48" />
  </a>
</p>

🏪 **Microsoft Store**: **[https://apps.microsoft.com/detail/9NTL1MQ8FVW0](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)** ｜ 🌐 **[Official Website (`GuardShelf`)](https://zhenxing-zhang.github.io/)**  
📘 **[English User Manual](docs/USER_MANUAL_EN.md)** ｜ 📘 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)** ｜ ⬇️ **[All Releases](../../releases/latest)** ｜ 📜 **[License](LICENSE.txt)**

</div>

---

> **Why FormatGuard?**  
> Long technical reports, theses, and formal Word/WPS documents often cannot be uploaded to cloud tools or online AI services, and many workstations operate completely offline. **FormatGuard** runs on a **100% deterministic local OOXML rule engine** — zero internet access, zero cloud uploads, and zero unintended text modifications. Unzip and run directly to audit formatting, apply live embedded Track Changes, and export spotless final documents while keeping your original files untouched.

> **Distribution Notice**: This repository is the official binary release hub, bilingual user documentation, and issue tracker for **FormatGuard (`格审`)** (**portable executables only; source code is not published**). Free for personal, academic, research, and daily office use under [LICENSE.txt](LICENSE.txt) and [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt).

---

## 1. Live Demo Preview & Full Walkthrough Video

<div align="center">

![FormatGuard Animated Workflow Preview](assets/demo_preview.gif)

🎬 **NEW `v1.1.1` Full `27:04` 24-Chapter 1080p Detailed Walkthrough (Natural Spoken English Voiceover + Pure English UI + Dual EN/ZH Subtitles + 24 Native MP4 Chapters + Offline Click-to-Jump HTML Player, `83.98 MB`)**: Download `FormatGuard_v1.1.1_Detailed_Tutorial_1080p_Bilingual.mp4` + `FormatGuard_v1.1.1_Tutorial_Player_Bilingual.html` from **[Releases](../../releases/latest)**  
🎬 **Quick `04:37` Overview**: `FormatGuard_Demo_Tutorial_1080p_Bilingual.mp4` ([Script & SRT](docs/video/VIDEO_SCRIPT_BILINGUAL.md))

</div>

### Real-Machine HD Screenshots (100% Unretouched, Synthetic Demo Report)

| Global Audit · 6-Color Precision Markers & Batch Fix | Live Embedded Microsoft Word Track Changes (~260ms Sync) |
| :---: | :---: |
| ![FormatGuard English Global Audit Workbench](assets/screenshots_en/en_01_workbench_global.png) | ![Live Embedded Microsoft Word Track Changes](assets/screenshots_en/en_06_embedded_live_word.png) |

| "Finish Review" · Flexible Multi-Version Deliverables | Standalone Mode · Live Redline Balloons & Item Undo |
| :---: | :---: |
| ![Finish Review Multi-Version Export Modal](assets/screenshots_en/en_03_finish_review_modal.png) | ![Standalone Repaired Workbench with Revision Balloons](assets/screenshots_en/en_02_workbench_detail_repaired.png) |

<details>
<summary>Click to view more screenshots: Office Backstage Start, Editable Template Library &amp; 6-Tab Rule Card</summary>

| Office Backstage Start Screen · Staged Import | Editable Built-in &amp; Saved Template Library |
| :---: | :---: |
| ![Office Backstage Start Screen](assets/screenshots_en/en_00_home_dropzone.png) | ![Editable Template Library](assets/screenshots_en/en_00b_template_menu.png) |

| 6-Tab Visual Rule Card · Strictly Aligned with Word Options |
| :---: |
| ![Lightweight Rule Card](assets/screenshots_en/en_04_rule_card.png) |

</details>

---

## 2. Quick Download (`v1.2.0` Microsoft Store & Universal All-in-One Portable)

- **Recommended for Windows 10 / 11 (1-Click Official Install, Microsoft-Signed, Zero SmartScreen Popups)**:  
  👉 **[Get FormatGuard Free on Microsoft Store (`9NTL1MQ8FVW0`)](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)**
- **Universal Portable Offline ZIP** (one single pure-English package covering Windows 7 SP1 through Windows 11, 32-bit & 64-bit, zero Python installation, 19-module native C hardened build):

| Edition | Supported Windows Versions | Size | Download |
| :--- | :--- | :---: | :--- |
| **Microsoft Store Edition** | Windows 10 (1809+) / Windows 11 (Microsoft-Signed `9NTL1MQ8FVW0`) | Official Store | **[Install on Store ↗](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)** |
| **`FormatGuard_Universal.zip`** | **Windows 7 SP1 (32/64-bit)**, Win8, Win10, Win11 (All-in-One) | 20.01 MB | **[Download ZIP ↗](../../releases/download/v1.2.0/FormatGuard_Universal.zip)** |

> **Verify Archive Integrity (`SHA-256`, PowerShell)**:
> ```powershell
> Get-FileHash .\FormatGuard_Universal.zip -Algorithm SHA256
> ```
> Expected SHA-256: `68603328C0571FF9D63CD0B854EA8CC69783373FA643D9E6E16142765451DB20` ([SHA256SUMS.txt](SHA256SUMS.txt))

---

## 3. 30-Second Quickstart

1. **Extract & Launch**: Unzip the full archive to any local folder (e.g., `D:\FormatGuard\`) and double-click **`FormatGuard.exe`** (click **`EN`** / **`中`** in the top-right bar anytime to toggle English & Chinese UI; double-click **`Create_Desktop_Shortcut.vbs`** to add a desktop shortcut).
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

## 5. Core Highlights (`v1.2.0`)

- **Microsoft Office Classic Blue UI, Backstage Staged Import & Editable Templates**: Clean `#185ABD` native desktop design with uniform `38px` command bar, Word-style horizontal ruler, `26px` bottom status bar, `Ctrl + Mouse Wheel` font-size zoom, 2-page Backstage Start Screen (`Open Document` with in-place file staging & unconfigured-template confirmation + `Format Rules` studio), and full in-place Edit / Delete / Restore support across all built-in and saved templates.
- **Zero-False-Alarm First Launch (`Basic Audit`) & 6-Partition Master Toggles**: Opens cleanly in **Basic Audit (Punct & Spaces Only)** by default so any document has zero false style alarms until you import a template or opt in; includes **Blank Rule Card (All Checks Off)**, one-click **`Punct Only` / `Uncheck All`** scope buttons, and independent master checkboxes on every Rule Card partition.

- **100% Pure-Offline & Privacy-First**: Runs entirely locally with zero cloud APIs, zero document uploads, and zero background network calls — available via **Microsoft Store** and **zero-patch Win7 SP1 3-tier portable builds** (WebView2 → Offline Browser → Native Win32 Classic Desktop).
- **1,000–10,000+ Page Mega-Document Chapter Mode & Zero-Tampering Export**: 1–2s hardware-adaptive streaming probe splits giant manuscripts cleanly with **100% audit parity** vs. Full-Doc Mode, locked-field read-only Word mirror, right-pane **Safe Text Edit** (locking equations, images & `SEQ`/`REF` fields into unbreakable capsules), and **O(1)-RAM streaming export + Zero-Tampering Integrity Gate**.
- **Full 4-Quadrant Union Parity (`Standalone / Embedded Word/WPS × Chapter / Full-Doc`)**: ~260ms live Track Changes inside real Word/WPS with Win32 Job cleanup, dedicated **burnt-orange heading-jump alert boxes** cleanly separated from cyan heading font highlights, pinpoint dark focus box, live paper color filtering, unified top Current-Paragraph pill bar & live font/layout readout, 0ms instant snap-jump, and Standalone Dual-Split sync scrolling.
- **Compact 6-Partition Rule Card & Bilingual Precision Engine**: Expandable/deletable 1–9 heading levels with smart relative sub-chains (`一、→ 1. → 1.1 → 1.1.1`), Word-faithful Font/Paragraph/Tab Stops dialogs, 10 bilingual punctuation/quote-font/GB-space checks, 8 independent ZH/EN figure & table caption spacing selectors, borderless `(a)(b)(c)(d)` subfigure table recognition, full-stack OMML/MathType/EQ/formula-image auditing, and 3-tier fix granularity (`Single Spot` / `Para Rule` / `Group`).

---

## 6. FAQ

- **Why does Windows SmartScreen show *"Windows protected your PC"*?**  
  FormatGuard is distributed as independent freeware without a commercial EV code-signing certificate. After verifying the SHA-256 checksum above, click **"More info" → "Run anyway"** (you can even disconnect your network before launching to verify its offline execution).
- **How do I check for newer versions or submit feedback?**  
  Click **`About / Feedback`** in the top-right bar. Core auditing makes zero network requests; only when you explicitly click **`Check for Updates`** (read-only manifest check with one-click browser jump to **[GuardShelf](https://zhenxing-zhang.github.io/#download)**) or **`Send to Developer Email`** will it touch the network. Offline PCs can use one-click Copy / Export `.txt`, or visit [Issues](../../issues) from a connected device.
