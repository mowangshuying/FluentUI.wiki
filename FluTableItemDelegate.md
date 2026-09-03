# FluTableItemDelegate

> **Languages:** English | [简体中文](FluTableItemDelegate-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The item delegate of `FluTableView`, painting cell hover/selection states consistent with the Fluent theme.

Inherits: `FluTableItemDelegate` → `QStyledItemDelegate`.

## Usage

```cpp
#include "controls/FluTableItemDelegate.h"

auto* w = new FluTableItemDelegate(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluTableItemDelegate(FluTableView* parent)` | Constructor. |

### Public Methods
| Method |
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

## Styling

`FluTableItemDelegate` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTreeView](FluTreeView)
