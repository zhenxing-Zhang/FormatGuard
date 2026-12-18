# FormatGuard (`格审`) `v1.1.0` — Complete User Manual (English)

> **100% Pure-Offline Desktop Workbench · Zero Python Required · Strictly Read-Only Originals · Windows 7 (32-bit) to Windows 11 (64-bit)**  
> 中文手册：[中文完整使用手册](USER_MANUAL_ZH.md) ｜ Home：[README.md](../README.md)

---

## Table of Contents

1. [Download, Extraction & First Launch](#1-download-extraction--first-launch)
2. [Workbench Overview & 6-Color Semantic Highlights](#2-workbench-overview--6-color-semantic-highlights)
3. [Four Core Workflows](#3-four-core-workflows)
4. ["Finish Review" — Flexible Multi-Version Deliverables](#4-finish-review--flexible-multi-version-deliverables)
5. [Six-Dimension Audit Coverage](#5-six-dimension-audit-coverage)
6. [Shortcuts, Bilingual UI, Themes & Feedback](#6-shortcuts-bilingual-ui-themes--feedback)
7. [Frequently Asked Questions (FAQ)](#7-frequently-asked-questions-faq)

---

## 1. Download, Extraction & First Launch

### 1.1 Choose Your Installation Method (100% Identical Features)
- **Microsoft Store Edition (Recommended for Windows 10 1809+ / Windows 11)**: Install free in 1 click from **[Microsoft Store (`9NTL1MQ8FVW0`)](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)** — Microsoft-signed, zero SmartScreen popups, automatic updates.
- **Universal Portable ZIP (`FormatGuard_Universal.zip`, 19.42 MB)**: One single pure-English archive covering **Windows 7 SP1 (32/64-bit), Windows 8, Windows 10, and Windows 11**! Bundles a zero-CRT launcher, official Microsoft Win7 UCRT, and a 3-tier UI fallback (WebView2 → Local Offline Browser → Pure Win32 Classic Desktop) requiring zero manual patches.

### 1.2 Extract & Run (30 Seconds)
1. **Unzip the entire archive** to a folder such as `D:\FormatGuard\`.
2. Double-click **`FormatGuard.exe`** to launch.
3. Optional: Double-click **`Create_Desktop_Shortcut.vbs`** in the same folder to create a desktop shortcut with the green shield `G` icon.

> ⚠️ **Important**: Never move `FormatGuard.exe` out of its folder by itself — it must remain alongside the `_internal` folder.

### 1.3 Windows SmartScreen Verification
For the portable ZIP archive, Windows SmartScreen may show *"Windows protected your PC"* on first run:
1. Verify the ZIP's SHA-256 hash against [SHA256SUMS.txt](../SHA256SUMS.txt):
   ```powershell
   Get-FileHash .\FormatGuard_Universal.zip -Algorithm SHA256
   ```
2. Click **"More info" → "Run anyway"**. You may disconnect from the internet before launching to verify its 100% offline execution.

---

## 2. Workbench Overview & 6-Color Semantic Highlights

Click **`EN`** in the top-right bar to switch the entire workbench, tooltips, rule cards, and audit diagnostics into English:

![FormatGuard Pure English Workbench](../assets/screenshots_en/en_02_workbench_detail_repaired.png)

### Key Areas
- **Top Bar**: `File ▾` (open `.docx/.doc/.wps` or drag & drop), `Templates ▾` & preset selector, `Standalone` vs. `Embed Word/WPS ▾`, `Save Folder ▾`, `Hide Highlights`, `中 / EN`, `Theme ▾`, `Feedback`, and `▲` (collapse top bar for extra reading room).
- **Right Review Pane**: Drag the divider to resize, or click **`Hide ▸`** to collapse into a slim edge rail. Switch cleanly between **`Global`** (grouped by issue type with one-click `Fix(N)` / `Undo(N)` and inline expandable details) and **`Item`** (focused item-by-item inspection).
- **Color-Coded Precision Markers** (character- and span-level — never red-washing entire paragraphs):
  - 🔵 **Blue** — Font family & font size mismatches (`0.5 pt` accuracy; protects math & superscripts)
  - 🩵 **Sky** — Multi-level heading styles & numbering jumps
  - 🟠 **Amber** — Paragraph line spacing, indentation, fake space indents, redundant blank lines
  - 🟣 **Purple** — Display/inline equations, math fonts, tab-stop alignment & numbering parentheses
  - 🟢 **Teal** — Table borders (three-line / grid), repeat headers, row page-breaks, cell blank lines
  - 🔴 **Rose** — Punctuation, mismatched brackets, duplicate punctuation & stray spacing
  - ✅ **Emerald** — Repaired items (paired with live revision balloons or native Word Track Changes)

---

## 3. Four Core Workflows

### Workflow A: Start with a Built-in Preset (10 Seconds)
1. Pick a built-in template from the top dropdown (e.g., **`English Academic / Technical Report`**, Chinese Thesis, Official Document Standard GB/T 9704, or Engineering Report).
2. Drag and drop your `.docx / .doc / .wps` file into the window. FormatGuard scans the entire report offline in seconds.

### Workflow B: Import Any Reference Template or Paste Text Rules
1. Click **`Templates ▾` → `Import Word/WPS Template or Sample...`** to extract page margins, L1–L5 heading styles, body fonts, table rules, and equation formatting directly from your organization's official `.docx/.dotx/.doc/.wps` reference document;
   - Or choose **`Paste Text Formatting Rules...`** to parse written style guidelines into a structured rule card.
2. Open **`Templates ▾` → `View / Fine-Tune Rule Card...`** to inspect or tweak any parameter and optionally save it permanently into your local template library.

### Workflow C: Live Embedded Microsoft Word / WPS Track Changes (Recommended)
1. Click **`Embed Word/WPS ▾`** and pick **Microsoft Word** or **WPS Office**.
2. FormatGuard embeds a real Word/WPS window seamlessly inside the left stage on a safe working copy (`*_格审实时修订稿.docx`) with native **Track Changes enabled**, supporting **Revision / Original / Side-by-Side Split** views.
3. Click any single fix or group **`Fix(N)`** in the Review Pane — Word/WPS applies native Track Changes redlines in **~260ms**!
4. Full rollback anytime:
   - Click **`↩ Undo(N)`** on any group card to revert that group;
   - Click **`↩`** on any item or revision balloon to revert a single change;
   - Press **`Ctrl + Z`** for multi-step global undo (even undoing `Undo All`).
5. Built-in **Win32 Job Object** protection automatically saves your work and cleanly terminates any FormatGuard-spawned Office instance on exit — **zero lingering zombie processes**.

![Embedded Live Microsoft Word Workbench](../assets/screenshots_en/en_06_embedded_live_word.png)

### Workflow D: Standalone Offline Mode (Zero Office Required)
On machines without Microsoft Word or WPS installed, stay in **`Standalone`** mode to inspect, apply fixes, preview live revision balloons, and export lossless OOXML `.docx` deliverables directly.

---

## 4. "Finish Review" — Flexible Multi-Version Deliverables

Even if a long report has hundreds of warnings and you only choose to fix 5 of them, click the green **`✓ Finish`** button at the bottom-right:

![Finish Review Deliverable Selector](../assets/screenshots_en/en_03_finish_review_modal.png)

Select any combination of deliverables (your original file remains **100% untouched**):
1. **✅ Highlighted Tracked Copy**: Automatically strips ALL unfixed 6-color review markers and keeps **ONLY** your approved changes marked with emerald highlights + native Word Track Changes redlines + explanatory Word comment balloons (*Before / After / Reason*).
2. **✅ Spotless Clean Final**: Zero shading, zero Track Changes, zero comment balloons — preserves all approved fixes and manual edits, ready to submit or print immediately.
3. **⬜ Working Copy (optional cleanup in Embedded mode)**: Choose whether to keep or auto-delete the temporary live working copy once finalized.

---

## 5. Six-Dimension Audit Coverage

| Dimension | Capabilities |
| :--- | :--- |
| **Fonts & Sizes** | Separate CJK & Latin/digit font checks, `0.5 pt` size precision, automatic protection for formulas, citations & superscripts/subscripts |
| **Headings & Zones** | Document title + L1–L5 heading rules, numbering continuity checks; automatically skips cover pages, TOC, references & sign-off zones |
| **Paragraphs & Blank Lines** | Exact / At-Least / Multiple line spacing, first-line indent, alignment, Keep-with-Next, fake space-indent removal, physical blank-line removal with undo |
| **Tables & Captions** | Header/body typography, three-line or grid borders, repeat header row across pages, prevent row splitting, auto-fit width, cell blank-line cleanup, caption numbering (including spaceless CJK captions); **smart penetration of large form-container cells** (e.g., proposal/mid-term/grant forms) without corrupting outer form borders |
| **Equations & Math** | Supports **Word/WPS native OMML**, **MathType / WPS OLE equations** (including **MathType `MACROBUTTON` auto-numbering** & **Word `#(1)` built-in numbering**), legacy **Word `{ EQ ... }` math fields** (CJK Ruby-safe), optional **missing-number alerts** for unnumbered display equations, center+right tab stops & borderless 3-col tables, fixed-spacing clipping alerts, and 4-layer offline formula-image vs. real-figure classification with manual gray-zone confirmation *(Note: MathType binary OLE objects are audited/repaired for outer alignment, spacing & numbering without modifying proprietary internal font sizes)* |
| **Punctuation & Spacing** | Mixed half/full-width punctuation, mismatched brackets (protects `1)` lists, decimals & URLs), duplicate punctuation, stray spaces |

---

## 6. Shortcuts, Bilingual UI, Themes & Feedback

- **`Ctrl + Z`**: Multi-step global undo stack.
- **`中 / EN`**: Instant bilingual switch across all UI controls, tooltips, and audit diagnostics.
- **`Theme ▾`**: 4 serious, clutter-free Metro themes (Microsoft Blue, Soft Sage Green, Minimal Light, Nokia Dark).
- **`About / Feedback`**: Built-in dialog featuring a strictly manual-click **`Check for Updates`** button (zero background traffic; reads the [GuardShelf Official Hub](https://zhenxing-zhang.github.io/) manifest only when clicked and offers a one-click browser download link) plus sanitized diagnostics (OS version, architecture, Office status — **never includes file paths or document text**) with one-click online submission or offline Copy / Export `.txt`.

---

## 7. Frequently Asked Questions (FAQ)

1. **Will FormatGuard ever overwrite my original report?**  
   **No.** Originals are opened strictly read-only. Every working copy and final deliverable is written to a new file.
2. **Is it safe for privacy-sensitive or offline environments?**  
   **Yes.** All parsing, auditing, and XML repair execute 100% locally with zero telemetry or cloud APIs.
3. **Where are my saved templates and preferences stored?**  
   In `%LOCALAPPDATA%\FormatGuard\`. Upgrading to a newer release folder preserves your saved templates and settings automatically.
