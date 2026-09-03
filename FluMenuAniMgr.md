# FluMenuAniMgr

> **Languages:** English | [简体中文](FluMenuAniMgr-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

Animation manager driving round-menu open/close and submenu slide/fade animations.

Inherits: `FluMenuAniMgr` → `QObject`.

## Usage

```cpp
#include "controls/FluMenuAniMgr.h"

auto* w = new FluMenuAniMgr(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMenuAniMgr(FluRoundMenu* menu, FluMenuAniType aniType = FluMenuAniType::none)` | Constructor. |

### Public Slots
| Slot |
|---|
| `virtual void onValueChanged()` |
| `virtual void updateMenuViewport()` |

### Public Methods
| Method |
|---|
| `virtual QSize availableViewSize(QPoint pos)` |
| `virtual QPoint calcFinalPos(QPoint pos)` |
| `QSize getMenuSize()` |
| `virtual void exec(QPoint pos)` |
| `static FluMenuAniMgr* make(FluRoundMenu* roundMenu, FluMenuAniType type)` |

## Styling

`FluMenuAniMgr` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
