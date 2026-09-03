# FluWindowKitWindow

> **语言：** [English](FluWindowKitWindow) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QMainWindow` 的 qwindowkit 窗口，应用 Fluent 样式，用于标准应用窗口。

继承：`FluWindowKitWindow` → `QMainWindow`。

## 用法

```cpp
#include "controls/FluWindowKitWindow.h"

auto* w = new FluWindowKitWindow(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluWindowKitWindow(QWidget *parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluWindowKitWindow` 在构造与主题切换时自动加载 `FluWindowKitWindow.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluWindowKitWindow.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)
- [FluMSWindow](FluMSWindow-zh-CN)
- [FluWindowKitWidget](FluWindowKitWidget-zh-CN)
- [FluWindowKitTitleBar](FluWindowKitTitleBar-zh-CN)
