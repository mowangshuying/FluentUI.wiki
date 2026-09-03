# FluTreeViewItemDelegate

> **Languages:** English | [简体中文](FluTreeViewItemDelegate-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The item delegate of `FluTreeView`, painting tree rows (hover/selected, expand glyphs) in Fluent style.

Inherits: `FluTreeViewItemDelegate` → `QStyledItemDelegate`.

## Usage

```cpp
#include "controls/FluTreeViewItemDelegate.h"

auto* w = new FluTreeViewItemDelegate(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTreeViewItemDelegate(FluTreeView* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void paint(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawBackground(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawCheckBox(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |
| `void drawIndicator(QPainter* painter, const QStyleOptionViewItem& option, const QModelIndex& index) const` |

## Styling

`FluTreeViewItemDelegate` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
