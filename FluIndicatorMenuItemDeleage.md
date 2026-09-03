# FluIndicatorMenuItemDeleage

> **Languages:** English | [简体中文](FluIndicatorMenuItemDeleage-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A menu item delegate variant drawing a check indicator for checkable items.

Inherits: `FluIndicatorMenuItemDeleage` → `FluMenuItemDelegate`.

## Usage

```cpp
#include "controls/FluIndicatorMenuItemDeleage.h"

auto* w = new FluIndicatorMenuItemDeleage(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluIndicatorMenuItemDeleage(QObject *parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void paint(QPainter *painter, const QStyleOptionViewItem &option, const QModelIndex &index) const override` |

## Styling

`FluIndicatorMenuItemDeleage` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
