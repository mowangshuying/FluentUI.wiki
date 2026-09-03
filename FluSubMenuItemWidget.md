# FluSubMenuItemWidget

> **Languages:** English | [简体中文](FluSubMenuItemWidget-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

The embedded widget rendering a submenu header row inside its parent round menu during open/close animation.

Inherits: `FluSubMenuItemWidget` → `QWidget`.

## Usage

```cpp
#include "controls/FluSubMenuItemWidget.h"

auto* w = new FluSubMenuItemWidget(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSubMenuItemWidget(FluRoundMenu* menu, QListWidgetItem* item, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void showMenuSig(QListWidgetItem* item)` |

### Public Methods
| Method |
|---|
| `QListWidgetItem* getItem()` |
| `FluRoundMenu* getMenu()` |

## Styling

`FluSubMenuItemWidget` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
