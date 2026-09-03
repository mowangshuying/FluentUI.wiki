# FluVFlyout

> **Languages:** English | [简体中文](FluVFlyout-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical flyout popup panel anchored to a target widget, used as the base for confirm/color flyouts.

Inherits: `FluVFlyout` → `FluWidget`.

## Usage

```cpp
#include "controls/FluVFlyout.h"

auto* w = new FluVFlyout(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVFlyout(QWidget* target, FluFlyoutPosition position = FluFlyoutPosition::Top)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setShadowEffect()` |

## Styling

`FluVFlyout` loads `FluVFlyout.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVFlyout.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
- [FluToolTip](FluToolTip)
