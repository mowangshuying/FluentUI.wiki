# FluConfirmFlyout

> **Languages:** English | [简体中文](FluConfirmFlyout-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A confirm flyout (`FluVFlyout` subclass) showing a question with confirm/cancel buttons, anchored to the invoking widget.

Inherits: `FluConfirmFlyout` → `FluVFlyout`.

## Usage

```cpp
#include "controls/FluConfirmFlyout.h"

auto* w = new FluConfirmFlyout(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluConfirmFlyout(QWidget* target, FluFlyoutPosition position = FluFlyoutPosition::Top)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setTitle(QString title)` |
| `void setInfo(QString info)` |
| `void setOk(QString ok)` |
| `void setCancel(QString cancel)` |

## Styling

`FluConfirmFlyout` loads `FluConfirmFlyout.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluConfirmFlyout.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
