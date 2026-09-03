# FluPivotTitleBar

> **语言：** [English](FluPivotTitleBar) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluPivot` 的标题条带，承载 `FluPivotTitleBarItem` 分区标题。

继承：`FluPivotTitleBar` → `FluWidget`。

## 用法

```cpp
#include "controls/FluPivotTitleBar.h"

auto* w = new FluPivotTitleBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPivotTitleBar(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addTitleBarItem(FluPivotTitleBarItem* item)` |
| `void setCurTitleBarItem(FluPivotTitleBarItem* titleBarItem)` |

## 样式

`FluPivotTitleBar` 在构造与主题切换时自动加载 `FluPivotTitleBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPivotTitleBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
