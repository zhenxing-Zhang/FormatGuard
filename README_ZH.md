<div align="center">

<img src="assets/logo.png" alt="格审 FormatGuard" width="112" height="112" />

# 格审 FormatGuard

**100% 纯离线本地运行 Word / WPS 长报告格式审查、内嵌实时修订与无损修复工作台**

### 🌐 **[English](README.md)** ｜ **简体中文**

**版本：`v1.0.0`** · **[格盾工具架 GuardShelf](https://zhenxing-zhang.github.io/) 旗舰 #01** · **纯离线零上传 · 直接改 XML 零 AI 幻觉** · **免装 Python** · **Win7 32 位 ~ Win11 64 位全兼容**

🌐 **[格盾工具架官网 (`GuardShelf`)](https://zhenxing-zhang.github.io/)** ｜ 📖 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)** ｜ 📘 **[English User Manual](docs/USER_MANUAL_EN.md)** ｜ 🎬 **[全流程英文口语/中文翻译教程脚本与字幕](docs/video/VIDEO_SCRIPT_BILINGUAL.md)** ｜ ⬇️ **[前往 Releases 下载](../../releases/latest)** ｜ 📜 **[许可协议 LICENSE](LICENSE.txt)**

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
| **Win10 / Win11 64 位原生版** | Windows 10（1809+）/ Windows 11 64 位 | 24.27 MB | `68E793C6A1B3AB898951B5A5B920CA0B26C732401C77C3267D6065132EDB1AD2` | [Releases 页面下载](../../releases/latest) |
| **Win7 32 位全兼容版** | **Windows 7 SP1（32/64 位）**、Win8、Win10、Win11 全通吃 | 16.40 MB | `70187513363213EFCB35CD2FCBC11E54AE45A661D67A4877D6DF4CDD8952B925` | [Releases 页面下载](../../releases/latest) |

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

## 四、为什么坚持「直接改 XML + 100% 纯离线」而非云端 AI 排版？

`.docx` 本质上是国际开放标准 **OOXML（ISO/IEC 29500，ZIP + XML）**。格审底层采用本地确定性规则引擎精准修改 XML 格式属性节点（或调用本机已安装 Word/WPS 官方接口），从原理上杜绝云端大模型重生成文档可能带来的语义改写与幻觉风险：

| 核心维度 | 格审 FormatGuard（本地确定性 XML 引擎） | 常见云端 AI / 大模型排版方式 |
| :--- | :--- | :--- |
| **数据隐私与网络** | **核心审查与修复 100% 纯离线零上传**，断网照常工作，文档不离开本机 | 通常需将全文上传至云端服务器或在线 API |
| **零 AI 幻觉** | 只精准操作字体/字号/间距/编号等 XML 格式节点，**绝不改写原句、绝不吞字或编造数据** | 模型重读重写全文时可能悄悄改动原意、遗漏段落或改变数据 |
| **公式与复杂表格** | 原生保护 Word/WPS OMML、MathType OLE（含自动编号）、老式 `EQ` 域与大表格表单结构 | 重建文档时易丢失 MathType 公式或压坏复杂合并表格 |
| **修订透明与撤回** | 每处修改实时呈现在真实 Word/WPS 原生红线修订与批注中，支持单条/按组撤回与 `Ctrl+Z` | 黑盒式输出整篇结果，逐条复核成本极高 |
| **网络控制与成本** | 免账号、无 Token 费用、平时 0 后台联网；仅手动点击「检查新版本」或「发送反馈」才按需联网 | 常需注册登录、按次/字数订阅付费，且长文档易受上下文限制 |

---

## 五、核心亮点

- **100% 纯离线零上传**：完全本地运行，不调用云端服务、不上传任何文档、平时零后台联网，离线电脑与日常办公机均可安心保护文档隐私。
- **真实 Word / WPS 内嵌联动 + 底层零僵尸进程**：内嵌模式单条修订 ~260ms 极速生效；内置 **Win32 Job Object** 进程守护，退出软件自动保存并彻底回收后台 Office 实例，不留隐藏残留、不拖慢电脑。
- **六大维度精准体检**：严格区分 `仿宋_GB2312` vs `仿宋`、0.5 pt 字号、1~5 级多级标题、行距与伪缩进、**正文与表格单元格多余空行物理清除**、三线表与跨页属性、**大表格表单容器穿透识别**（开题/中期/基金申报表不漏审）、**Word/WPS 原生 OMML + MathType（含 `MACROBUTTON` 自动编号）+ Word `#(1)` + 老式 `{ EQ ... }` 域公式 + 独立公式缺号提醒**、四层纯离线「公式图片 vs 真插图」判别与中英标点检查。
- **中英双语、4 套清爽主题 & 纯手动检查更新**：一键 `中 / EN` 切换，内置 4 套经典主题；右上角 **`关于/反馈`** 内置**纯手动「检查新版本」按钮**（平时 0 联网，主动点击才只读拉取 **[格盾工具架 GuardShelf 官网](https://zhenxing-zhang.github.io/)** 版本清单并提供一键浏览器跳转下载）。

---

## 六、常见问题速答

- **Windows 弹出蓝色“Windows 已保护你的电脑”怎么办？**  
  本工具为个人纯离线免费软件，暂未购置商业代码签名证书。核对上方 SHA-256 一致后，在蓝屏弹窗点**「更多信息」→「仍要运行」**即可（可断网验证零联网）。
- **如何检查新版本或提交 Bug / 建议？**  
  点击软件右上角 **`关于/反馈`**——平时使用 0 后台网络请求；联网电脑可手动点击 **`检查新版本`**（只读获取最新版本并一键跳转 [格盾工具架官网](https://zhenxing-zhang.github.io/#download)）或一键发送脱敏反馈至开发者邮箱；离线电脑可一键复制或导出 `.txt`（绝不含文档路径或正文），也可在 [Issues](../../issues) 留言。
