> **语言：** [English](Home) | 简体中文

欢迎来到 **FluentUI** 维基！

FluentUI 是一个基于 Qt 6 / C++17 的 Fluent Design 组件库，将微软 WinUI 3（Fluent）的界面风格带给桌面应用。它附带一个开箱即用的 **Gallery** 演示应用（59 个控件展示页面）以及 **76 个单控件示例**。

## 特性

- **187 个 Fluent 控件** — 按钮、输入、导航、浮出、数据表格、时间线、取色器等等
- **三套内置主题** — `light`、`dark`、`atomOneDark`，每套主题 195 份分控件 QSS 样式（共 585 份）
- **与 WinUI 3 对齐** — 视觉效果、动画与状态切换均参考官方 `microsoft-ui-xaml` 源码
- **无边框窗口** — `FluFrameLessWidget` 与 `FluWindowKitWidget` 基类（framelesshelper 与 qwindowkit 静态链接）
- **2300+ 图标** — 通过 `FluAwesomeType` 枚举映射 Segoe Fluent Icons 字体
- **国际化** — 控件与 Gallery 的 `en-US` / `zh-CN` 翻译文件
- **自定义绘制的动画控件** — 如 `FluProgressBar`（WinUI3 风格不确定模式双片滑动动画）、`FluProgressRing`、`FluToolTip`（顶层淡入淡出）
- **PySide6 绑定** — 可选的 Python 绑定（`FluWidget`、`FluPushButton`、`FluIconButton`）

## 文档

- [CHN-01 快速开始](CHN-01-快速开始) — 构建与运行
- [CHN-02 项目结构](CHN-02-项目结构)
- [CHN-03 架构与关键模式](CHN-03-架构设计)
- [CHN-04 控件清单](CHN-04-控件清单)
- [CHN-05 主题与 QSS](CHN-05-主题与QSS)
- [CHN-06 Python 绑定](CHN-06-Python绑定)
- [CHN-07 参与贡献](CHN-07-参与贡献)

## 控件详解

高频 / 重点控件的使用示例与 API 参考（每个页面都有对应的 [English](Home) 版本）：

**按钮**
- [FluPushButton（标准按钮）](FluPushButton-zh-CN)
- [FluIconButton（图标按钮）](FluIconButton-zh-CN)
- [FluToggleButton（开关按钮）](FluToggleButton-zh-CN)
- [FluDropDownButton（下拉按钮）](FluDropDownButton-zh-CN)
- [FluSplitButton（拆分按钮）](FluSplitButton-zh-CN)
- [FluRepeatButton（重复按钮）](FluRepeatButton-zh-CN)

**输入**
- [FluLineEdit（单行输入框）](FluLineEdit-zh-CN)
- [FluPasswordBox（密码输入框）](FluPasswordBox-zh-CN)
- [FluAutoSuggestBox（自动建议框）](FluAutoSuggestBox-zh-CN)
- [FluSlider（滑块）](FluSlider-zh-CN)
- [FluRatingControl（星级评分）](FluRatingControl-zh-CN)

**选择**
- [FluCheckBox（复选框）](FluCheckBox-zh-CN)
- [FluRadioButton（单选按钮）](FluRadioButton-zh-CN)
- [FluToggleSwitch（开关）](FluToggleSwitch-zh-CN)
- [FluComboBoxEx（下拉列表）](FluComboBoxEx-zh-CN)

**数据**
- [FluListView（列表视图）](FluListView-zh-CN)
- [FluTableView（表格视图）](FluTableView-zh-CN)
- [FluTreeView（树视图）](FluTreeView-zh-CN)
- [FluPagination（分页）](FluPagination-zh-CN)

**导航**
- [FluHNavigationView（顶部导航栏）](FluHNavigationView-zh-CN)
- [FluVNavigationView（侧边导航面板）](FluVNavigationView-zh-CN)

**悬浮与反馈**
- [FluToolTip（提示气泡）](FluToolTip-zh-CN)
- [FluProgressBar（进度条）](FluProgressBar-zh-CN)
- [FluProgressRing（环形进度）](FluProgressRing-zh-CN)
- [FluInfoBadge（数字徽章）](FluInfoBadge-zh-CN)

---
[English version](Home)