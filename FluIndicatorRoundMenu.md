# FluIndicatorRoundMenu

> **Languages:** English | [简体中文](FluIndicatorRoundMenu-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `FluRoundMenu` variant whose checkable items show indicator marks via `FluIndicatorMenuItemDeleage`.

Inherits: `FluIndicatorRoundMenu` → `FluRoundMenu`.

## Usage

```cpp
#include "controls/FluIndicatorRoundMenu.h"

auto* w = new FluIndicatorRoundMenu(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluIndicatorRoundMenu(QWidget* parent = nullptr)` | Constructor. |
| `FluIndicatorRoundMenu(QString title, FluAwesomeType iconType, QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void popup(QPoint pos)` |

## Styling

`FluIndicatorRoundMenu` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
