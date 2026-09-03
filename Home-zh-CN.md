# FluentUI Wiki

> **语言：** [English](Home) | 简体中文

欢迎来到 **FluentUI** Wiki —— Qt 6 / C++17 Fluent Design 组件库的文档中心。本库为桌面应用带来 Microsoft WinUI 3 的视觉与交互体验，附带 **Gallery** 演示（59 个控件页）与 **76 个单控件示例**。

## 特性

- **187 个 Fluent Design 控件** —— 按钮、输入、导航、浮层、数据表格、时间线、取色器等
- **三套内置主题** —— `light`、`dark`、`atomOneDark`，每套均含逐控件 QSS 样式（共 585 个）
- **对齐 WinUI 3** —— 视觉规格、动画与状态过渡源自官方 `microsoft-ui-xaml` 源码
- **无边框窗口** —— `FluFrameLessWidget` 与 `FluWindowKitWidget` 基类（静态链接 framelesshelper 与 qwindowkit）
- **2300+ 图标** —— Segoe Fluent Icons 字体，经 `FluAwesomeType` 枚举映射
- **国际化** —— 控件与 Gallery 的 `en-US` / `zh-CN` 翻译文件
- **自绘动画控件** —— 如 `FluProgressBar`（WinUI3 风格不确定态动画）、`FluProgressRing`、`FluToolTip`（顶层淡入淡出）
- **PySide6 绑定** —— 可选 Python 绑定（`FluWidget`、`FluPushButton`、`FluIconButton`）

## 从这里开始

| 章节 | 内容 |
|---|---|
| [快速开始](Guide-01-Getting-Started-zh-CN) | 构建并运行组件库、Gallery 与示例 |
| [项目结构](Guide-02-Project-Structure-zh-CN) | 仓库布局与模块地图 |
| [架构设计](Guide-03-Architecture-zh-CN) | 基类、关键模式与设计决策 |
| [控件清单](Guide-04-Controls-zh-CN) | 按功能分组的全部 187 个控件，均链接专属文档页 |
| [主题与 QSS](Guide-05-Theming-zh-CN) | 主题体系、QSS 规范与状态选择器 |
| [Python 绑定](Guide-06-Python-Bindings-zh-CN) | PySide6 绑定的构建与使用 |
| [参与贡献](Guide-07-Contributing-zh-CN) | 如何新增/修复控件 |

## 专题

- [图标 —— 使用 Segoe Fluent Icons 字体](Topic-Icons-zh-CN)
- [无边框窗口 —— framelesshelper 与 qwindowkit](Topic-Frameless-Windows-zh-CN)
- [示例索引 —— 全部 76 个可运行 Demo](Examples-Index-zh-CN)
- [常见问题](FAQ-zh-CN) · [更新日志](Changelog-zh-CN)

## 控件文档

每个控件都有专属文档页，包含概述、用法、完整 API 表、样式说明与相关控件。可通过右侧**侧边栏**浏览，或从[控件清单](Guide-04-Controls-zh-CN)进入。

重点控件：[FluPushButton](FluPushButton-zh-CN) · [FluIconButton](FluIconButton-zh-CN) · [FluLineEdit](FluLineEdit-zh-CN) · [FluComboBox](FluComboBox-zh-CN) · [FluListView](FluListView-zh-CN) · [FluToolTip](FluToolTip-zh-CN) · [FluProgressBar](FluProgressBar-zh-CN) · [FluHNavigationView](FluHNavigationView-zh-CN) · [FluVNavigationView](FluVNavigationView-zh-CN) · [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
