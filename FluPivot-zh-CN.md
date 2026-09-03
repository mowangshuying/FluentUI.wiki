# FluPivot

> **语言：** [English](FluPivot) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

WinUI Pivot 风格页面容器：`FluPivotTitleBar` 标题行 + 堆叠内容区，切换分区时带滑动下划线。

继承：`FluPivot` → `FluWidget`。

## 用法

```cpp
#include "controls/FluPivot.h"

auto* w = new FluPivot(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPivot(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void pivotItemChanged(FluPivotTitleBarItem* item)` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addPivotItem(QString key, QWidget* widget)` |
| `void addPivotItem(FluPivotTitleBarItem* item, QWidget* widget)` |

## 样式

`FluPivot` 在构造与主题切换时自动加载 `FluPivot.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPivot.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
