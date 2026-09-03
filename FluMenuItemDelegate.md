# FluMenuItemDelegate

> **Languages:** English | [简体中文](FluMenuItemDelegate-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

Base `QStyledItemDelegate` painting menu items (icon, text, shortcut, hover/selected background) in Fluent style.

Inherits: `FluMenuItemDelegate` → `QStyledItemDelegate`.

## Usage

```cpp
#include "controls/FluMenuItemDelegate.h"

auto* w = new FluMenuItemDelegate(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMenuItemDelegate(QObject *parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `bool isSeparator(QModelIndex index) const` |
| `void paint(QPainter *painter, const QStyleOptionViewItem &option, const QModelIndex &index) const override` |

## Styling

`FluMenuItemDelegate` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
