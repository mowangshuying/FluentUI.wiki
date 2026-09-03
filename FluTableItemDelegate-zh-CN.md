# FluTableItemDelegate

> **语言：** [English](FluTableItemDelegate) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluTableView` 的单元格委托，绘制与 Fluent 主题一致的悬停/选中态。

继承：`FluTableItemDelegate` → `QStyledItemDelegate`。

## 用法

```cpp
#include "controls/FluTableItemDelegate.h"

auto* w = new FluTableItemDelegate(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluTableItemDelegate(FluTableView* parent)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setHoverRow(int hoverRow)` |
| `void setPressedRow(int pressedRow)` |
| `void setSelectedRows(std::list<QModelIndex> indexList)` |
| `QSize sizeHint(const QStyleOptionViewItem& option, const QModelIndex& index) const override` |
| `QWidget* createEditor(QWidget* parent, const QStyleOptionViewItem& option, const QModelIndex& index) const override` |
| `void updateEditorGeometry(QWidget* editor, const QStyleOptionViewItem& option, const QModelIndex& index) const override` |
| `void drawSelfIndicator(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawSelfBackground(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawSelfCheckBox(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void paint(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const override` |

## 样式

`FluTableItemDelegate` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTreeView](FluTreeView-zh-CN)
