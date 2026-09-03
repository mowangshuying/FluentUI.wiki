# FluScaleButton

> **Languages:** English | [简体中文](FluScaleButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A push button that scales up/down on hover and press using property animation, providing a tactile zoom feedback.

Inherits: `FluScaleButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluScaleButton.h"

auto* w = new FluScaleButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScaleButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void initTimer()` |
| `void scaleByPercentage(float scale)` |

## Styling

`FluScaleButton` loads `FluScaleButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluScaleButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
