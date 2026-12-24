<div align="center">

<img src="assets/logo.png" alt="格审 FormatGuard" width="112" height="112" />

# 格审 FormatGuard

**100% 纯离线本地运行 Word / WPS 长报告格式审查、内嵌实时修订与无损修复工作台**

### 🌐 **[English](README.md)** ｜ **简体中文**

**版本：`v1.2.0`** · **[格盾工具架 GuardShelf](https://zhenxing-zhang.github.io/) 旗舰 #01** · **纯离线零上传 · 直接改 XML 零 AI 幻觉** · **万页级流畅审修** · **Win7 32 位 ~ Win11 64 位全兼容**

<p>
  <a href="https://apps.microsoft.com/detail/9NTL1MQ8FVW0">
    <img src="assets/badge_ms_store_zh.svg" alt="微软应用商店免费安装 Microsoft Store" height="48" />
  </a>
  &nbsp;&nbsp;
  <a href="https://github.com/zhenxing-Zhang/FormatGuard/releases/download/v1.2.0/FormatGuard_Universal.zip">
    <img src="assets/badge_portable_zh.svg" alt="下载绿色全兼容便携包 FormatGuard_Universal.zip" height="48" />
  </a>
</p>

🏪 **微软应用商店直达**：**[https://apps.microsoft.com/detail/9NTL1MQ8FVW0](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)** ｜ 🌐 **[格盾工具架官网 (`GuardShelf`)](https://zhenxing-zhang.github.io/)**  
📘 **[中文完整使用手册](docs/USER_MANUAL_ZH.md)** ｜ 📘 **[English User Manual](docs/USER_MANUAL_EN.md)** ｜ ⬇️ **[全部 Releases](../../releases/latest)** ｜ 📜 **[许可协议 LICENSE](LICENSE.txt)**

</div>

---

> **设计初衷**：日常大量长篇报告、学位论文与技术文档往往不便上传至云端或在线工具，许多办公电脑也长期处于离线或仅本地网络环境。**格审 FormatGuard** 全程基于**本地确定性规则引擎**运行——无需联网、不依赖云端或在线 AI、绝不篡改正文文字，解压双击即可使用，在充分保护文档隐私的前提下高效完成格式体检、内嵌实时修订与定稿交付。

> **发布声明**：本仓库为 **格审 FormatGuard** 的官方安装包发布、图文使用手册与问题反馈专页（**仅发布免安装可执行程序，不公开源代码**）。软件免费供个人、高校科研、教学及日常办公使用，具体条款见 [LICENSE.txt](LICENSE.txt) 与 [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt)。

---

## 一、动态预览与完整实操演示视频

<div align="center">

![格审 FormatGuard 全流程动态演示](assets/demo_preview.gif)

🎬 **最新 `v1.1.1` 完整 `27:04` 全 24 章 1080p 精讲教程（自然英文口语配音 + 全英文实机界面 + 中英双语精准字幕 + 24 组原生章节书签 + 离线双语目录跳转播放页，`83.98 MB`）**：请在 **[Releases 页面](../../releases/latest)** 下载 `FormatGuard_v1.1.1_Detailed_Tutorial_1080p_Bilingual.mp4` 及配套 `FormatGuard_v1.1.1_Tutorial_Player_Bilingual.html`  
🎬 **快速上手 `04:37` 双语精简演示**：`FormatGuard_Demo_Tutorial_1080p_Bilingual.mp4`（[配套脚本与字幕](docs/video/VIDEO_SCRIPT_BILINGUAL.md)）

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
<summary>点击展开更多截图：Office 风格启动页、可增删改模板库、非联动审修视图 &amp; 6 大分区规则卡</summary>

| 双页式 Office 启动页 · 大画布拖放暂存 | 设置规范模板 · 内置与个人模板均可改可删 |
| :---: | :---: |
| ![Office风格启动页](assets/screenshots/00_home_dropzone_zh.png) | ![设置规范模板库](assets/screenshots/00b_template_menu_zh.png) |

| 非联动模式 · 实时审修与逐条对比 | 6 大分区可视化规则卡 · 严格对齐 Word 选项 |
| :---: | :---: |
| ![非联动模式实时审修](assets/screenshots/02_workbench_detail_repaired_zh.png) | ![轻量模板规则卡](assets/screenshots/04_rule_card_zh.png) |

</details>

---

## 二、快速下载（`v1.2.0` 微软应用商店 & 绿色全兼容通用包）

- **Win10 / Win11 首选（微软官方签名，免费一键安装，彻底消除系统未签名提示）**：  
  👉 **[Microsoft Store 微软应用商店一键安装（`9NTL1MQ8FVW0`）](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)**
- **绿色便携全兼容通用包**（一个包通吃 Windows 7 SP1 至 Windows 11 32/64 位，纯英文目录与程序名，免装 Python，19 模块原生 C 机器码加固）：

| 版本 | 适用操作系统 | 体积 | 下载入口 |
| :--- | :--- | :---: | :--- |
| **Microsoft Store 微软应用商店版** | Windows 10（1809+）/ Windows 11（微软官方签名 `9NTL1MQ8FVW0`） | 官方商店 | **[前往微软商店安装 ↗](https://apps.microsoft.com/detail/9NTL1MQ8FVW0)** |
| **`FormatGuard_Universal.zip`** | **Windows 7 SP1（32/64 位）**、Win8、Win10、Win11 全通吃 | 20.01 MB | **[直接下载 ZIP ↗](../../releases/download/v1.2.0/FormatGuard_Universal.zip)** |

> **如何核验下载包未被篡改（PowerShell `SHA-256`）**：
> ```powershell
> Get-FileHash .\FormatGuard_Universal.zip -Algorithm SHA256
> ```
> 校验值：`68603328C0571FF9D63CD0B854EA8CC69783373FA643D9E6E16142765451DB20`（同步见 [SHA256SUMS.txt](SHA256SUMS.txt)）

---

## 三、30 秒上手使用方式

1. **完整解压运行**：将下载的 `FormatGuard_Universal.zip` 解压至任意目录（如 `D:\FormatGuard\`），双击 **`FormatGuard.exe`** 启动（也可双击 **`Create_Desktop_Shortcut.vbs`** 一键生成桌面绿盾图标；右上角随时切换 `[中]` / `[EN]` 界面）。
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

## 五、核心亮点（`v1.2.0`）

- **全新 Microsoft Office 经典蓝界面 + 双页暂存启动页 + 模板可改可删**：采用 Office 经典蓝（`#185ABD`）桌面视觉体系、统一 `38px` 单行命令栏、Word 水平标尺、`26px` 底部原生状态栏与 `Ctrl + 鼠标滚轮` 丝滑字号缩放；双页启动页清晰分离「导入待审文件」（页内暂存 + 未设模板提醒弹窗）与「设置规范模板」（基础审查 / 现有模板 / 自定义设计），内置与个人模板全面支持原地修改、删除及一键恢复默认。
- **首次打开零误报（「基础审查」）+ 六分区独立总开关**：首次启动默认仅查客观标点与空格硬伤（字体、字号、页边距、表格与公式默认全部不勾选，绝不乱报样式错误），预设置顶提供「空白规则卡（全部不检查）」，规则卡顶部提供「仅查标点空格 / 全部不检查」快捷切换与六大分区各自独立总开关。

- **100% 纯离线零上传 + 微软商店 & Win7 零补丁全兼容**：完全本地运行、平时零后台联网；Win10/11 可从 **Microsoft Store** 一键安装，Win7 SP1 老机便携版内置零 CRT 外壳 + 微软原版 UCRT + 三层界面自动兜底（WebView2 → 本地离线浏览器 → 纯 Win32 经典桌面），开箱即用。
- **千页/上万页超大文档智能分章 + 零篡改流式导出**：1～2 秒流式预检按本机硬件自适应分章，与整篇审查 **100% 严格等价**；内嵌 Word 采用锁域只读镜像保护全篇交叉引用，右侧**「安全改字」**将公式/图片/`SEQ`/`REF` 域锁为保护胶囊；支持 **O(1) 低内存流式导出 + 整篇/分章统一的零篡改结构门禁校验**。
- **四象限全功能拉齐（`非内嵌 / 内嵌 Word/WPS（含弹出窗）× 分章 / 整篇`）**：真实 Word/WPS 实时红线修订 + Win32 Job 零僵尸进程回收，标题越级/跳号采用**独立焦橙色告警框**与天蓝标题字体框分离，新增真 Word 深色聚焦框、顶部色标实时过滤 Word 纸面标色、全模式统一顶部当前段标记栏与实时字体读数、0ms 极速弹射定位与非内嵌双屏同步滚动。
- **六分区精简规则卡 & 双语精细审修**：1～9 级自由增删标题 + 混搭相对连号一键顺延，Word 原生口径字体/段落/制表位弹窗；10 项中英双语标点、西文弯引号字体修复与国标空格开关；8 档中英文独立图题/表题空格规范；表格封装 `(a)(b)(c)(d)` 组合子图穿透识别；全栈 OMML/MathType/EQ/公式截图审查，支持单点修复 / 本段同类 / 同组全修三档精准粒度。

---

## 六、常见问题速答

- **Windows 弹出蓝色“Windows 已保护你的电脑”怎么办？**  
  本工具为个人纯离线免费软件，暂未购置商业代码签名证书。核对上方 SHA-256 一致后，在蓝屏弹窗点**「更多信息」→「仍要运行」**即可（可断网验证零联网）。
- **如何检查新版本或提交 Bug / 建议？**  
  点击软件右上角 **`关于/反馈`**——平时使用 0 后台网络请求；联网电脑可手动点击 **`检查新版本`**（只读获取最新版本并一键跳转 [格盾工具架官网](https://zhenxing-zhang.github.io/#download)）或一键发送脱敏反馈至开发者邮箱；离线电脑可一键复制或导出 `.txt`（绝不含文档路径或正文），也可在 [Issues](../../issues) 留言。
