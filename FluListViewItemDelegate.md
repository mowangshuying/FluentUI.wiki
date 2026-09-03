# FluListViewItemDelegate

> **Languages:** English | [简体中文](FluListViewItemDelegate-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The `QStyledItemDelegate` behind `FluListView`, painting hover/selected backgrounds with Fluent rounded corners.

Inherits: `FluListViewItemDelegate` → `QStyledItemDelegate`.

## Usage

```cpp
#include "controls/FluListViewItemDelegate.h"

auto* w = new FluListViewItemDelegate(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluListViewItemDelegate(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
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

## Styling

`FluListViewItemDelegate` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
- [FluTreeView](FluTreeView)
