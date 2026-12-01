# Public Releases / 公开成品下载

独立桌面与离线小工具成品发布仓库（开箱即用，不含开发源码）。

---

## 成品列表

| 项目 | 当前版本 | 适用系统 | 简介 | 直接下载 |
| --- | --- | --- | --- | --- |
| **《楚汉纵横》Chuhan Xiangqi** | `v1.0.0` | Windows 10/11 64 位 | 纯离线中国象棋（皮卡鱼大师级引擎、1–3 候选支招、白话飞刀与陷阱解说、通用竞赛棋例、棋谱保存与导入） | [ChuhanXiangqi-v1.0.0-Windows-x64-Portable.zip](https://github.com/werelearning/public-releases/releases/download/chuhan-xiangqi-v1.0.0/ChuhanXiangqi-v1.0.0-Windows-x64-Portable.zip) |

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
