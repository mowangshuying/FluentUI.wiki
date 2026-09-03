# FluTreeViewItemDelegate

> **语言：** [English](FluTreeViewItemDelegate) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluTreeView` 的行委托，以 Fluent 风格绘制树节点（悬停/选中、展开箭头）。

继承：`FluTreeViewItemDelegate` → `QStyledItemDelegate`。

## 用法

```cpp
#include "controls/FluTreeViewItemDelegate.h"

auto* w = new FluTreeViewItemDelegate(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTreeViewItemDelegate(FluTreeView* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void paint(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawBackground(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawCheckBox(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawIndicator(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |

## 样式

`FluTreeViewItemDelegate` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
