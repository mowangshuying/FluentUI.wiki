# FluTabWidget

> **语言：** [English](FluTabWidget) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

应用 Fluent QSS 的 `QTabWidget`（圆角页签、主题化面板边框）。

继承：`FluTabWidget` → `QTabWidget`。

## 用法

```cpp
#include "controls/FluTabWidget.h"

auto* w = new FluTabWidget(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTabWidget(QWidget *parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluTabWidget` 在构造与主题切换时自动加载 `FluTabWidget.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTabWidget.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
