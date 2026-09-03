# FluColorLabel

> **语言：** [English](FluColorLabel) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

渲染色块的 `QLabel`，用于取色器中预览颜色。

继承：`FluColorLabel` → `QLabel`。

## 用法

```cpp
#include "controls/FluColorLabel.h"

auto* w = new FluColorLabel(this);
```

## API
除基类外无新增成员。

## 样式

`FluColorLabel` 在构造与主题切换时自动加载 `FluColorLabel.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluColorLabel.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
