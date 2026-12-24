# FormatGuard (`格审`) `v1.2.0` — Official Release Notes

<p>
  <a href="https://apps.microsoft.com/detail/9NTL1MQ8FVW0">
    <img src="https://raw.githubusercontent.com/zhenxing-Zhang/FormatGuard/main/assets/badge_ms_store_en.svg" alt="Get it free from Microsoft Store" height="46" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/zhenxing-Zhang/FormatGuard/releases/download/v1.2.0/FormatGuard_Universal.zip">
    <img src="https://raw.githubusercontent.com/zhenxing-Zhang/FormatGuard/main/assets/badge_portable_en.svg" alt="Download Universal Portable ZIP" height="46" />
  </a>
</p>

> **Microsoft Store (Win10/11 1-Click Official Install — Microsoft-Signed, Zero SmartScreen Popups)**:  
> 👉 **[https://apps.microsoft.com/detail/9NTL1MQ8FVW0](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)**  
> **Official Website (`GuardShelf`)**: [https://zhenxing-zhang.github.io/](https://zhenxing-zhang.github.io/)

---

## English Highlights (`v1.2.0`)

- **Microsoft Office Classic Blue (`#185ABD`) Native Desktop UI Overhaul**:
  - Redesigned the entire interface into a crisp Microsoft Office Classic Blue visual system with `4px` precision geometry, 100% inline pure-offline SVG icons (zero external resources), and 4 harmonized themes (Office Classic Blue, Dark Mode, Sage Eye-Care, Swiss Monochrome).
  - Rebuilt the workbench command bar into a uniform `38px` pure-white single-row toolbar (`Standalone | Word/WPS ▾`, direct `Rules` button, zero text overlap at `1280px`), added a Word-style horizontal document ruler, single-row non-wrapping filter tabs, and a unified `26px` bottom native status bar (`Full-Doc / Chapter` switcher, live paragraph format readout, view switcher, and interactive zoom slider).
- **New 2-Page Office Backstage Start Screen & Safe Staged Import**:
  - Separated the left blue navigation rail cleanly into **`Open Document`** and **`Format Rules`** (`Basic Audit` / `Existing Templates` / `Custom Design`: `Paste Formatting Guidelines` & `Custom Rule Card`), eliminating unexpected file-picker popups and duplicate buttons.
  - Importing, dragging, or picking a running Word/WPS document now **stages the file cleanly in place** inside a generous drop canvas with two clear next-step actions (**`Configure Rules`** and **`Enter Audit →`**), plus a gentle confirmation dialog if you enter an audit before configuring a format template.
- **Editable & Deletable Template Library + Mouse-Wheel Zoom + Native Icon & Full EN Polish**:
  - Every built-in preset and personal saved template now supports **in-place editing (`Edit`)**, **persistent deletion (`Del`)**, and **one-click `↺ Restore Defaults`**.
  - Added smooth **`Ctrl + Mouse Wheel`** document font & paper zoom (`50%–200%`), direct wheel zoom over the bottom-right zoom bar, click-to-reset `100%`, and `Ctrl + +/-/0` shortcuts.
  - Fixed Windows native window titlebar and taskbar icon loading (`16×16` + `32×32/48×48` + dedicated `AppUserModelID`) and completed a full zero-CJK-leak English audit across every bar, chapter label, tooltip, and modal.

---

## 简体中文更新亮点（`v1.2.0`）

- **全新 Microsoft Office 经典蓝（`#185ABD`）原生桌面界面重构**：
  - 全面焕新为微软 Office 经典蓝设计体系，采用规整 `4px` 桌面控件圆角、100% 纯离线矢量 SVG 图标，并提供 4 套和谐主题（Office 经典蓝、暗夜深灰、柔和护眼、瑞士极简）。
  - 审查工作台顶部重铸为统一 `38px` 纯白单行命令栏（`非联动 | 联动 Word/WPS ▾`、直达 `规则卡` 按钮、`1280px` 屏幕零重叠），新增 Word 风格水平标尺、单行不换行分类筛选标签与统一 `26px` 底部原生状态栏（`整篇模式 / 分章模式` 切换、实时段落格式读数、视图切换与缩放滑块）。
- **双页式 Office Backstage 启动页 + 文件暂存引导动线**：
  - 左侧蓝栏彻底理顺为 **`导入待审文件`** 与 **`设置规范模板`**（内设 `基础审查` / `现有模板` / `自定义设计` 三大板块，清晰呈现 `粘贴文字要求` 与 `自定义规则卡`），彻底消除按钮重复与误弹窗。
  - 导入或拖入文档后停留在宽敞的居中大画布中暂存，下方直观给出 **`设置规范模板`** 与 **`进入审查 →`** 两个引导按钮；若尚未设置规范模板直接点击进入审查，会自动弹出友好确认窗口提示是否继续或前往配置规范。
- **内置/个人模板全支持修改与删除 + 滚轮缩放字号 + 原生图标与英文精修**：
  - 现有模板库中所有内置通用模板与个人保存模板均支持直接 **`修改`**（原地更新不产生重复副本）与 **`删除`**，并自带 **`↺ 恢复默认内置模板`** 一键防误删兜底。
  - 非联动预览新增 **`Ctrl + 鼠标滚轮`**、右下角缩放区直接滚轮、`Ctrl + +/-/0` 快捷键及单击百分比一键复位 `100%`，丝滑等比调节文档字号与纸面尺寸。
  - 彻底修复 Windows 窗口标题栏与任务栏原生图标加载时序问题，并完成全界面中英双语零残留体检（分章栏、镜像条、弹窗、状态栏及提示文案全面对齐）。

---

## Downloads & SHA-256 Checksum (`v1.2.0`)

| Asset | Description | Size |
| :--- | :--- | :---: |
| **`FormatGuard_Universal.zip`** | **Universal All-in-One Portable** (Windows 7 SP1 32/64-bit – Windows 11, pure-English `FormatGuard.exe`, zero-patch 3-tier fallback, 19 native C `.pyd`) | **20.01 MB** |
| **`SHA256SUMS.txt`** | Checksum manifest for archive verification | 92 Bytes |

- **`FormatGuard_Universal.zip` SHA-256**: `68603328C0571FF9D63CD0B854EA8CC69783373FA643D9E6E16142765451DB20`
- 🎬 **24-Chapter Detailed Bilingual Walkthrough Video (`27:04`, 1080p)**: Available directly in [`v1.1.1` Release](https://github.com/zhenxing-Zhang/FormatGuard/releases/tag/v1.1.1) (`FormatGuard_v1.1.1_Detailed_Tutorial_1080p_Bilingual.mp4`).
