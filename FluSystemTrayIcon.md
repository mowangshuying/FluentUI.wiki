# FluSystemTrayIcon

> **Languages:** English | [简体中文](FluSystemTrayIcon-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `QSystemTrayIcon` wrapper wiring tray icon, tooltip and `FluSystemTrayMenu` context menu.

Inherits: `FluSystemTrayIcon` → `QSystemTrayIcon`.

## Usage

```cpp
#include "controls/FluSystemTrayIcon.h"

auto* w = new FluSystemTrayIcon(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSystemTrayIcon(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `FluSystemTrayMenu* getSystemTrayMenu()` |

## Styling

`FluSystemTrayIcon` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
