# FluSystemTrayMenu

> **Languages:** English | [简体中文](FluSystemTrayMenu-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `FluRoundMenu` subclass used as the context menu of `FluSystemTrayIcon`.

Inherits: `FluSystemTrayMenu` → `FluRoundMenu`.

## Usage

```cpp
#include "controls/FluSystemTrayMenu.h"

auto* w = new FluSystemTrayMenu(this);
```

## API
### Public Methods
| Method |
|---|
| `contentsMargins()` |
| `sizeHint()` |

## Styling

`FluSystemTrayMenu` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
