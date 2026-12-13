<div align="center">

<img src="assets/logo.png" alt="格审 FormatGuard" width="112" height="112" />

# 格审 FormatGuard

**100% 纯离线本地运行 Word / WPS 长报告格式审查、内嵌实时修订与无损修复工作台**

*100% Pure-Offline, Local-Only Word / WPS Document Format Auditor, Live Embedded Track-Changes & Lossless Repair Workbench*

**版本：`v1.0.0`** · **纯离线零上传（不依赖云端/AI）** · **免装 Python（解压即用）** · **原稿绝对只读** · **Win7 32 位 ~ Win11 64 位全兼容**

📖 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)** ｜ 📘 **[English User Manual](docs/USER_MANUAL_EN.md)** ｜ 🎬 **[全流程英文口语/中文翻译教程脚本与字幕](docs/video/VIDEO_SCRIPT_BILINGUAL.md)** ｜ ⬇️ **[前往 Releases 下载](../../releases/latest)** ｜ 📜 **[许可协议 LICENSE](LICENSE.txt)**

</div>

---

> **设计初衷**：日常大量长篇报告、学位论文与技术文档往往不便上传至云端或在线工具，许多办公电脑也长期处于离线或仅本地网络环境。**格审 FormatGuard** 全程基于**本地确定性规则引擎**运行——无需联网、不依赖云端或在线 AI、绝不篡改正文文字，解压双击即可使用，在充分保护文档隐私的前提下高效完成格式体检、内嵌实时修订与定稿交付。

> **发布声明**：本仓库为 **格审 FormatGuard** 的官方安装包发布、图文使用手册与问题反馈专页（**仅发布免安装可执行程序，不公开源代码**）。软件免费供个人、高校科研、教学及日常办公使用，具体条款见 [LICENSE.txt](LICENSE.txt) 与 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)。

---

## 一、动态预览与完整实操演示视频

<div align="center">

![格审 FormatGuard 全流程动态演示](assets/demo_preview.gif)

🎬 **完整 `04:37` 全英文界面与 Word 实操演示视频（自然英文口语配音 + 底部中英双语硬字幕，1080p · 8.40 MB）**：请在 **[Releases 页面](../../releases/latest)** 下载观看 `FormatGuard_Demo_Tutorial_1080p_Bilingual.mp4`  
📄 配套双语分镜脚本与 `.srt` 字幕：[VIDEO_SCRIPT_BILINGUAL.md](docs/video/VIDEO_SCRIPT_BILINGUAL.md) ｜ [双语字幕](docs/video/demo_subtitles_bilingual.srt) ｜ [EN CC](docs/video/demo_subtitles_en.srt) ｜ [中文 CC](docs/video/demo_subtitles_zh.srt)

</div>

### 实机高清截图（零修饰真实画面，全套采用虚构示范报告）

> 以下全部界面截图均基于**纯虚构脱敏示范报告**实机抓取，中英界面一键切换：

| 中文主工作台 · 6 色精准标错与分组批修 | 内嵌真实 Microsoft Word 实时修订（~260ms 响应） |
| :---: | :---: |
| ![中文主工作台全局审查](assets/screenshots/01_workbench_global_zh.png) | ![内嵌真实Microsoft Word实时修订](assets/screenshots/06_embedded_live_word_zh.png) |

| 「✓ 审查完毕」多版本灵活交付（清光未修花底纹） | 纯英文国际版工作台（`EN` 一键切换） |
| :---: | :---: |
| ![审查完毕三选一交付弹窗](assets/screenshots/03_finish_review_modal_zh.png) | ![纯英文国际版工作台](assets/screenshots/05_workbench_en.png) |

<details>
<summary>点击展开更多截图：非内嵌红线修订气球视图 &amp; 轻量模板规则卡</summary>

| 非内嵌模式 · 实时红线修订气球与单条撤回 | 轻量规则卡 · 严格对齐 Word 选项微调 |
| :---: | :---: |
| ![非内嵌模式实时审修](assets/screenshots/02_workbench_detail_repaired_zh.png) | ![轻量模板规则卡](assets/screenshots/04_rule_card_zh.png) |

</details>

---

## 二、快速下载（`v1.0.0` 一码双包）

两版功能 **100% 一致**，均免装 Python、解压即用：

| 版本 | 适用操作系统 | 体积 | 文件校验码（SHA-256） | 下载入口 |
| :--- | :--- | :---: | :--- | :--- |
| **Win10 / Win11 64 位原生版** | Windows 10（1809+）/ Windows 11 64 位 | 16.91 MB | `5CB6668778BFC366E3DFB671ADA7167AF803792F1882AD2CB88F08CCA29923B7` | [Releases 页面下载](../../releases/latest) |
| **Win7 32 位全兼容版** | **Windows 7 SP1（32/64 位）**、Win8、Win10、Win11 全通吃 | 13.60 MB | `C86C062EDC3C4821B901F2D8521C9C4B00CA710207A4C6D956532B6884212146` | [Releases 页面下载](../../releases/latest) |

> **如何核验下载包未被篡改（PowerShell）**：
> ```powershell
> Get-FileHash .\FormatGuard_Win10_Win11_x64.zip -Algorithm SHA256
> ```
> 核对结果与上表及 [SHA256SUMS.txt](SHA256SUMS.txt) 完全一致即可放心运行。

---

## 三、30 秒上手使用方式

1. **完整解压运行**：将下载的 `.zip` 解压至任意目录（如 `D:\FormatGuard\`），双击 **`格审_FormatGuard.exe`** 启动（也可双击 **`创建桌面快捷方式.vbs`** 生成桌面图标）。
2. **选定或导入规范**：直接选用内置预设（科研进展报告 / GB/T 9704 公文国标 / 高校学位论文 / 英文技术报告），或点 **`模板 ▾`** 导入单位 `.docx/.dotx/.doc/.wps` 范文 / 粘贴文字格式要求自动提取规则卡。
3. **拖入报告实时审修**：拖入待审长报告（支持 `.docx/.doc/.wps`）即刻 6 色精准标错；点顶栏 **`内嵌 Word/WPS ▾`** 可直接把真实 Word/WPS 嵌进工作台左侧实时划出原生红线修订，支持 **按组撤回、单条撤回、全局 `Ctrl+Z` 多步撤销**。
4. **一键双成品交付**：点右下角 **`✓ 审查完毕`**，自由勾选输出**「已修标亮修订版」**（自动清光未修处底纹，仅对已修处保留翠绿标亮 + 原生修订红线 + 修改原因批注）与**「干净终稿」**（0 底纹 0 修订 0 批注，直接提交打印），**原稿 100% 零改动**。

👉 详细步骤、Win7 老机离线组件清单及 6 色语义图解请查阅 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)**。

---

## 四、核心亮点

- **100% 纯离线零上传**：完全本地运行，不调用云端服务、不上传任何文档、无遥测追踪，离线电脑与日常办公机均可安心保护文档隐私。
- **真实 Word / WPS 内嵌联动 + 底层零僵尸进程**：内嵌模式单条修订 ~260ms 极速生效；内置 **Win32 Job Object** 进程守护，退出软件自动保存并彻底回收后台 Office 实例，不留隐藏残留、不拖慢电脑。
- **六大维度精准体检**：严格区分 `仿宋_GB2312` vs `仿宋`、0.5 pt 字号、1~5 级多级标题、行距与伪缩进、**正文与表格单元格多余空行物理清除**、三线表与跨页属性、**大表格表单容器穿透识别**（开题/中期/基金申报表不漏审）、**Word/WPS 原生 OMML + MathType（含 `MACROBUTTON` 自动编号）+ Word `#(1)` + 老式 `{ EQ ... }` 域公式 + 独立公式缺号提醒**、四层纯离线「公式图片 vs 真插图」判别与中英标点检查。
- **中英双语 & 4 套严肃简洁主题**：一键 `中 / EN` 切换，内置微软蓝昼 / 豆沙绿护眼 / 极简白灰 / 诺基亚暗夜 4 套主题，右侧「审查窗格」可自由拖拽宽度与一键折叠。

---

## 五、常见问题速答

- **Windows 弹出蓝色“Windows 已保护你的电脑”怎么办？**  
  本工具为个人纯离线免费软件，暂未购置商业代码签名证书。核对上方 SHA-256 一致后，在蓝屏弹窗点**「更多信息」→「仍要运行」**即可（可断网验证零联网）。
- **如何提交 Bug 或改进建议？**  
  点击软件右上角 **`反馈 / Feedback`**（联网可一键直达开发者邮箱，断网可复制或导出 `.txt`；诊断信息严格脱敏，不含任何文件路径或正文），或直接在本仓库 [Issues](../../issues) 留言。

---

## English Overview

**FormatGuard (`格审`) v1.0.0** is a **100% pure-offline, local-only, zero-Python-required Windows desktop workbench** for privacy-first Word/WPS document format auditing, live embedded Track Changes review, multi-step `Ctrl+Z` undo, and lossless OOXML repair. Powered purely by a deterministic local rule engine (no cloud uploads, no AI hallucinations, zero text tampering), it runs straight from an extracted folder across **Windows 7 (32-bit)** to **Windows 11 (64-bit)**.

- **Key Features**: 6-color precision issue highlights, live embedded Microsoft Word & WPS Track Changes (~260ms response, zero zombie Office processes via Win32 Job Object), built-in & imported template rule cards, flexible 3-checkbox **Finish Review** deliverables (*Highlighted Tracked Copy* + *Spotless Clean Final* with originals strictly read-only), and instant **CN / EN bilingual UI**.
- **Downloads**: Both **Windows 10/11 (x64)** and **Windows 7 SP1 (32-bit x86)** builds are available on [Releases](../../releases/latest) with verified [SHA256SUMS.txt](SHA256SUMS.txt).
- **Documentation**: Read the full **[English User Manual](docs/USER_MANUAL_EN.md)**. Provided as closed-source Freeware under [LICENSE.txt](LICENSE.txt) and [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt) (binary distribution only; source code is closed).
