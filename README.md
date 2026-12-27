# MFGA - 霞鹜文楷屏幕阅读版（取消红 1 版）

基于 **MFGA 17.1.2** 与 **霞鹜文楷屏幕阅读版 v1.530** 定制的 Android 全局字体模块（支持 Magisk / KernelSU / APatch），同步各上游最新字库与框架特性，**取消了时钟、月份、电话号中数字 `1` 自动变红的改动，保留蓝色 `@`**。

## 字体显示预览

> 以下预览均直接使用本模块 `v1.5` 内置的真实字体文件（`200/300/400/700.ttf`、`Roboto-Regular.ttf`、`DroidSansMonoitalic.ttf`、`AppleColorEmoji.ttf`、`NotoColorEmoji.ttf`）渲染生成。

### 综合效果预览
![MFGA 霞鹜文楷屏幕阅读版字体预览](font-preview.png)

### 红 `1` 取消前后对比
![红 1 取消前后实际渲染对比](red-one-compare.png)

## 内置版本一览（v1.5）

| 组件 / 字体 | 当前内置版本 | 说明 |
| :--- | :--- | :--- |
| **MFGA 核心框架** | `17.1.2.12-18-alpha2` | 适配 HyperOS 4 / Android 9~17，含新版 WebUI（字重调节、主字体上色、GMS 屏蔽记忆与恢复）、修复模块目录路径 |
| **霞鹜文楷屏幕阅读版** | `v1.530` | `400.ttf` 采用官方 Screen；`200/300.ttf` 采用官方真实 Light/Regular 并对齐 Roboto 2048 度量；`700.ttf` 矢量加粗 |
| **Maple Mono（英数 / 等宽）** | `v7.9` | 统一升级 `Roboto-Regular`/`Italic`（静态）与 `DroidSansMono`/`Italic`（可变）；保留蓝色 `@`（COLR+SVG），天然无红 `1` |
| **系统 Roboto Fallback** | `v3.016` | Android Variable Roboto（`wght/wdth/ital`），补全 Maple Mono 缺失西文符号 |
| **Apple Color Emoji** | `iOS 26.4`（Unicode 17.0） | 优先显示新版苹果 Emoji（含 Emoji 16.0/17.0） |
| **Noto Color Emoji** | `v2.057`（Unicode 18.0） | 苹果未覆盖的 Unicode 18.0 新 Emoji 自动回退至 Noto 彩色风格 |
| **全区补全字库** | MFGA 17.1.2 全套 | 含 `TempSeal`、`MFGA`、`Plangothic`（V2.9.5795）、`UnicodiaFunky`（3.2.8）、`Iosevka`、`Private-H1DDENADM1N`（Flyme/MEIZU）等 |

## 下载与安装

1. 前往本仓库右侧 [Releases](../../releases) 页面下载最新 `.zip` 安装包。
2. 在 **Magisk（≥ 28.0）** / **KernelSU（≥ 11986）** / **APatch** 中刷入压缩包并重启手机。
3. ColorOS / OxygenOS 设备建议在系统设置中将默认字体切换为 Roboto 以获得最佳全局覆盖效果。

## 致谢与许可

本模块所含字体及框架来自以下开源项目，具体字体来源与许可请参阅压缩包内的 `LICENSES.md`（无特殊说明均遵循 SIL OFL-1.1）：

- [MakeFontsGreatAgain (MFGA)](https://github.com/Numbersf/MakeFontsGreatAgain) — 咿云冷雨 (Numbersf)
- [LXGW WenKai (霞鹜文楷)](https://github.com/lxgw/LxgwWenKai) & [LxgwWenKai-Screen](https://github.com/lxgw/LxgwWenKai-Screen) — lxgw
- [Maple Mono](https://github.com/subframe7536/maple-font) — subframe7536
- [Magisk-iOS-Emoji](https://github.com/Keinta15/Magisk-iOS-Emoji) — Keinta15
- [Roboto 3 Classic](https://github.com/googlefonts/roboto-3-classic) — Google Fonts
- 原整合模块制作 — H1DDENADM1N
