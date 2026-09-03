# FluShortcutMenuItemDelegate

> **Languages:** English | [简体中文](FluShortcutMenuItemDelegate-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A menu item delegate variant that right-aligns shortcut text on items.

Inherits: `FluShortcutMenuItemDelegate` → `FluMenuItemDelegate`.

## Usage

```cpp
#include "controls/FluShortcutMenuItemDelegate.h"

auto* w = new FluShortcutMenuItemDelegate(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluShortcutMenuItemDelegate(QObject *parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void paint(QPainter *painter, const QStyleOptionViewItem &option, const QModelIndex &index) const override` |

## Styling

`FluShortcutMenuItemDelegate` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
