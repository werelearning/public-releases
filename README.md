# Public Releases / 公开成品下载

独立桌面与离线小工具成品发布仓库（开箱即用，不含开发源码）。

---

## 成品列表

| 项目 | 当前版本 | 适用系统 | 简介 | 直接下载 |
| --- | --- | --- | --- | --- |
| **《楚汉纵横》Chuhan Xiangqi** | `v1.0.0` | Windows 10/11 64 位 | 纯离线中国象棋（皮卡鱼大师级引擎、1–3 候选支招、白话飞刀与陷阱解说、通用竞赛棋例、棋谱保存与导入） | [ChuhanXiangqi-v1.0.0-Windows-x64-Portable.zip](https://github.com/werelearning/public-releases/releases/download/chuhan-xiangqi-v1.0.0/ChuhanXiangqi-v1.0.0-Windows-x64-Portable.zip) |
| **《反应之塔》Reaction Tower** | `v0.5.0` | Windows 10/11 64 位 | 纯离线有机人名反应学习与速查工具（120 反应分步弯箭头机理卡、120 张完整机理图、2,505 条错因解析、速览重点、118 元素周期表） | [ReactionTower-v0.5.0-Windows-x64-Portable.zip](https://github.com/werelearning/public-releases/releases/download/reaction-tower-v0.5.0/ReactionTower-v0.5.0-Windows-x64-Portable.zip) |

---

## 《楚汉纵横》（Chuhan Xiangqi）v1.0.0

- **发布页**：[chuhan-xiangqi-v1.0.0](https://github.com/werelearning/public-releases/releases/tag/chuhan-xiangqi-v1.0.0)
- **直接下载**：[ChuhanXiangqi-v1.0.0-Windows-x64-Portable.zip](https://github.com/werelearning/public-releases/releases/download/chuhan-xiangqi-v1.0.0/ChuhanXiangqi-v1.0.0-Windows-x64-Portable.zip)

### 核心特性
- **纯离线对弈**：内置官方 **Pikafish（皮卡鱼）** 引擎（休闲 / 高手 / 大师三档）与内置轻量 AI（入门 / 进阶 / 棋手三档），支持人机、双人对弈与模型互弈，无需联网、无需配置 API。
- **AI 指导与白话解说**：支持 1–3 个候选选点推荐与胜率展示，支持对局中与复盘时针对任意一手提问，提供简练准确的局势定性、飞刀（小连招）与陷阱规避白话解释。
- **竞赛棋例与棋谱存取**：遵循中国象棋通用竞赛棋例（长将/长捉等禁止着法不变判负，一捉一闲允许），支持保存与导入棋谱文件（未完局可续下，已完局可复盘）。
- **双入口运行**：同时提供**独立桌面窗口**与**本地网页版**入口，共享同目录棋局与历史对局数据。

### 使用说明
1. 下载压缩包后，**请先全部解压到任意本地文件夹**（勿在压缩包预览窗口内直接双击运行）。
2. 双击 `启动独立窗口.bat` 打开独立桌面版，或双击 `启动网页版.bat` 在浏览器中打开。
3. 独立桌面窗口依赖 Windows 系统自带的 **Microsoft Edge WebView2** 运行时；极少数旧电脑若缺失该组件，可直接使用 `启动网页版.bat`。
4. 棋局存档与历史棋谱均保存在解压目录下的 `data/` 与 `历史对局/` 文件夹中，拷贝整个目录即可带走棋谱。

### 文件校验与开源许可
- **文件大小**：`67.97 MiB`（`71,272,050` 字节）
- **SHA-256**：`00531bf56fba3285e0a1554acd2cb3078f0384f33706b5091826181ed5d3fa23`
- **开源许可**：
  - 内置官方 [Pikafish](https://github.com/official-pikafish/Pikafish) 引擎遵循 **GPLv3** 开源协议，完整许可与声明文件已随包附带于 `engines/pikafish/` 目录中；
  - 内置 Python 3.14.9 Windows Embeddable Package 遵循 **PSF-2.0** 协议。

---

## 《反应之塔》（Reaction Tower）v0.5.0

- **发布页**：[reaction-tower-v0.5.0](https://github.com/werelearning/public-releases/releases/tag/reaction-tower-v0.5.0)
- **直接下载**：[ReactionTower-v0.5.0-Windows-x64-Portable.zip](https://github.com/werelearning/public-releases/releases/download/reaction-tower-v0.5.0/ReactionTower-v0.5.0-Windows-x64-Portable.zip)

### 核心特性
- **120 个经典有机人名反应**：内置 1,879 张分子结构图与分步弯箭头动画（涵盖羰基缩合、重排、氧化还原、周环/自由基/芳环取代、金属催化与杂环合成），并配备 120 张可缩放拖拽的完整机理图（按 `M` 查看）。
- **无扣心诊断式学习**：不设扣心与淘汰机制，完整过完每一座塔以暴露薄弱点；答错自动标为「不清晰」，答对但心里没底可按 `U` 标为「蒙对的」，结算页可按 `V` 逐题回看错题。
- **全量展开式解析与存疑记录**：涵盖全部 475 道选择题与 360 道主产物题的 2,505 条错误选项逐条错因解析（AI 撰写并经独立复查），支持按 `F` 键记录存疑解析到本地清单。
- **图鉴速览重点与文献溯源**：主菜单按 `G` 进入速览重点，支持按阶段 / 仅不清晰筛选与 `← →` 翻页；按 `R` 查看经核对的参考文献、引用原因与 DOI/Crossref 检索入口。
- **118 号元素周期表与划词复制**：内置 PubChem 数据与 95 张单质实物高清照片（支持点击放大），全界面文字支持左键划选与 `Ctrl+C` / 右键一键复制。

### 使用说明
1. 下载压缩包后，**请先全部解压到任意本地文件夹**（切勿直接在压缩包预览窗口内双击运行）。
2. 双击 `反应之塔.exe` 即可启动，无需安装 Python 或任何第三方库，断网即可完整使用。
3. 学习进度与存疑记录自动保存在解压目录的 `save.json` 与 `flagged_explanations.json` 中（若目录只读则回退至 `%APPDATA%\ReactionTower\`），拷贝文件夹或存档即可迁移进度。
4. 可选：若有 Kürti–Czakó（`Strategic*.pdf`）或 March（`March*.pdf`）教材 PDF，可放到同级 `books\` 目录，参考文献中的教材条目即可离线直开。

### 文件校验与数据/图像署名
- **文件大小**：`44.79 MiB`（`46,964,032` 字节）
- **SHA-256**：`2f3a0c6979270694c03fbc1ede0870ec0e90943e140e4de80b5160ddc9b8cce8`
- **数据与图像来源**：
  - 反应内容与文献核对参考 Kürti–Czakó《Strategic Applications of Named Reactions in Organic Synthesis》与 March 第 7 版中文版；
  - 完整机理图来自 Wikimedia Commons / Wikipedia 与 Organic Chemistry Portal；
  - 元素周期表数值来自 PubChem (NIH) Periodic Table，单质实物图像来自 Wikimedia Commons / images-of-elements（CC BY 许可）。
