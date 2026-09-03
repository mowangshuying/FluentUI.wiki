# 常见问题

> **语言：** [English](FAQ) | 简体中文

## 需要哪个 Qt 版本？

主要支持 Qt **6.9.0**（MSVC 2022 64 位）；要求 C++17、CMake >= 3.20，以及 `Core`、`Widgets`、`Svg`、`Charts`、`Core5Compat` 模块。详见[快速开始](Guide-01-Getting-Started-zh-CN)。

## 如何在运行时切换主题？

调用 `FluThemeUtils::getUtils()->setTheme(FluTheme::Dark)`（或 `Light` / `AtomOneDark`）。它会发出 `themeChanged` 信号，所有控件自动重载各自的 QSS。详见[主题与 QSS](Guide-05-Theming-zh-CN)。

## 为什么修改属性后外观没有变化？

Fluent 控件使用 QSS *属性选择器*（如 `[toggled=true]`）。调用 `setProperty(...)` 之后必须执行 `style()->polish()`（或通过控件自带 setter 触发），Qt 才会重新计算选择器。库提供的 setter 已内置该处理。

## 如何使用图标？

图标来自 **Segoe Fluent Icons** 字体，经 `FluAwesomeType` 枚举映射（2300+ 字形）。使用 `FluIconButton(FluAwesomeType::Add, this)` 或任何接受 `FluAwesomeType` 的控件。详见[图标专题](Topic-Icons-zh-CN)。

## 能在 Python 中使用 FluentUI 吗？

可以 —— 提供实验性 PySide6 绑定（基于 Shiboken6 构建），基础构建当前导出的控件有限（`FluWidget`、`FluPushButton`、`FluIconButton`）。详见 [Python 绑定](Guide-06-Python-Bindings-zh-CN)。

## 如何创建带自定义标题栏的无边框窗口？

继承 `FluFrameLessWidget`（基于 framelesshelper）或 `FluWindowKitWidget`（基于 qwindowkit），或直接使用成品外壳 `FluMSWindow`。详见[无边框窗口专题](Topic-Frameless-Windows-zh-CN)。

## 可运行示例在哪里？

`examples/` 含 76 个单控件 Demo（构建为 `Examples.exe`）；完整展示为 `Gallery.exe`（59 个控件页）。详见[示例索引](Examples-Index-zh-CN)。

## 如何自定义控件样式？

每个控件加载 `stylesheet/{theme}/<控件名>.qss`。可以：(a) 修改自带 QSS；(b) 构造后调用 `setStyleSheet` 做逐实例覆盖；(c) 使用属性化绘制控件（如 `FluPPushButton` / `FluPMenu`），其颜色以 Q_PROPERTY 暴露。

## FluentUI 支持 Qt 5 吗？

不支持。本库仅面向 Qt 6（C++17，并使用了 Qt 6 API）。
