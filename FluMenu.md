# FluMenu

> **Languages:** English | [简体中文](FluMenu-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `QMenu` restyled with Fluent QSS (rounded corners, themed item highlight).

Inherits: `FluMenu` → `QMenu`.

## Usage

```cpp
#include "controls/FluMenu.h"

auto* w = new FluMenu(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMenu(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addAction(FluAction* action)` |

## Styling

`FluMenu` loads `FluMenu.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluMenu.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
- [FluToolTip](FluToolTip)
