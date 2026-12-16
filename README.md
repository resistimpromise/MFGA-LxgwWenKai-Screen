# MFGA - 霞鹜文楷屏幕阅读版（取消红 1 版）

基于 MFGA 与「霞鹜文楷屏幕阅读版」定制的 Android 全局字体模块（支持 Magisk / KernelSU / APatch），保留原版字体覆盖与排版特性，**取消了时钟、月份、电话号中数字 `1` 自动变红的改动**。

## 字体显示预览

> 以下预览均直接使用本模块内置的真实字体文件（`400.ttf`、`700.ttf`、`Roboto-Regular.ttf`、`DroidSansMonoitalic.ttf`、`AppleColorEmoji.ttf`）渲染生成。

### 综合效果预览
![MFGA 霞鹜文楷屏幕阅读版字体预览](font-preview.png)

### 红 `1` 取消前后对比
![红 1 取消前后实际渲染对比](red-one-compare.png)

## 下载与安装

1. 前往本仓库右侧 [Releases](../../releases) 页面下载最新 `.zip` 安装包。
2. 在 **Magisk（≥ 28.0）** / **KernelSU（≥ 11986）** / **APatch** 中刷入压缩包并重启手机。
3. ColorOS / OxygenOS 设备建议在系统设置中将默认字体切换为 Roboto 以获得最佳全局覆盖效果。

## 主要特性与改动

- **取消红 `1`**：已从 `Roboto-Regular.ttf`、`RobotoFlex-Regular.ttf`、`SysFont-Regular.ttf`、`SysSans-En-Regular.ttf` 中移除 `GSUB` `calt` 上下文替换规则（时钟 `XX:XX`、日期月份 `YYYY/MM/DD`、11 位连续数字电话号）及 `COLR` / `SVG` 表中 `one.red` 的彩色字形定义。
- **保留原有增强**：
  - 将「霞鹜文楷 Bold Medium」字重属性调整为 Regular，度量数据对齐 Android 默认 Roboto。
  - 保留蓝色 `@`、时间居中冒号（`colon.case`）、Maple Mono 连字特性。
  - 内置 Apple Emoji、Maple Mono（`DroidSansMonoitalic`）、原版 Roboto fallback、Flyme / MEIZU 等特殊符号及完整 Unicode 字形覆盖。
- **模块信息**：`module.prop` 制作者已修改为 `promise`。

## 致谢与许可

本模块所含字体及框架来自以下开源项目，具体字体来源与许可请参阅压缩包内的 `LICENSES.md`（无特殊说明均遵循 SIL OFL-1.1）：

- [MakeFontsGreatAgain (MFGA)](https://github.com/Numbersf/MakeFontsGreatAgain) — 咿云冷雨 (Numbersf)
- [LXGW WenKai (霞鹜文楷)](https://github.com/lxgw/LxgwWenKai) — lxgw
- [Maple Mono](https://github.com/subframe7536/maple-font) — subframe7536
- 原整合模块制作 — H1DDENADM1N
