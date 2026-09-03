# FluPivotTitleBarItem

> **语言：** [English](FluPivotTitleBarItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

单个 Pivot 分区标题（文本按钮），选中时显示下划线样式。

继承：`FluPivotTitleBarItem` → `QPushButton`。

## 用法

```cpp
#include "controls/FluPivotTitleBarItem.h"

auto* w = new FluPivotTitleBarItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPivotTitleBarItem(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setSelected(bool isSelected)` |
| `void setKey(QString key)` |
| `QString getKey()` |
| `void adjustItemSize()` |

## 样式

`FluPivotTitleBarItem` 在构造与主题切换时自动加载 `FluPivotTitleBarItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPivotTitleBarItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
