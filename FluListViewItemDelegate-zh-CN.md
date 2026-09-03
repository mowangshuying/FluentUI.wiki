# FluListViewItemDelegate

> **语言：** [English](FluListViewItemDelegate) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluListView` 背后的 `QStyledItemDelegate`，以 Fluent 圆角绘制悬停/选中背景。

继承：`FluListViewItemDelegate` → `QStyledItemDelegate`。

## 用法

```cpp
#include "controls/FluListViewItemDelegate.h"

auto* w = new FluListViewItemDelegate(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluListViewItemDelegate(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `QColor getBackgroundColorEx() const` |
| `void setBackgroundColorEx(QColor color)` |
| `QColor getHoverColorEx() const` |
| `void setHoverColorEx(QColor color)` |
| `QColor getIndicatorColorEx() const` |
| `void setIndicatorColorEx(QColor color)` |
| `QColor getTextColorEx() const` |
| `void setTextColorEx(QColor color)` |
| `void paint(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `QSize sizeHint(const QStyleOptionViewItem& option, const QModelIndex& index) const` |

## 样式

`FluListViewItemDelegate` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
- [FluTreeView](FluTreeView-zh-CN)
