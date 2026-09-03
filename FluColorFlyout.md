# FluColorFlyout

> **Languages:** English | [简体中文](FluColorFlyout-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A flyout hosting a color picker view, used to pick colors anchored to a target widget.

Inherits: `FluColorFlyout` → `FluWidget`.

## Usage

```cpp
#include "controls/FluColorFlyout.h"

auto* w = new FluColorFlyout(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluColorFlyout(QWidget* targetWidget)` | Constructor. |

### Signals
| Signal |
|---|
| `void colorChanged(QColor color)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addColorButton(FluColorButton* colorBtn, int row, int col)` |
| `void addColorButton(FluColorButton* colorBtn)` |
| `void addCustomButton(QWidget* widget)` |

## Styling

`FluColorFlyout` loads `FluColorFlyout.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluColorFlyout.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
