# FluWindowKitWidget

> **语言：** [English](FluWindowKitWidget) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 qwindowkit（静态链接）的窗口基类，作为 framelesshelper 的替代，提供原生体感的无边框窗口。

继承：`FluWindowKitWidget` → `QWidget`。

## 用法

```cpp
#include "controls/FluWindowKitWidget.h"

auto* w = new FluWindowKitWidget(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluWindowKitWidget(QWidget *parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluWindowKitWidget` 在构造与主题切换时自动加载 `FluWindowKitWidget.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluWindowKitWidget.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)
- [FluMSWindow](FluMSWindow-zh-CN)
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN)
- [FluWindowKitTitleBar](FluWindowKitTitleBar-zh-CN)
