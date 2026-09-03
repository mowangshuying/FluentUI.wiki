# FluRotationButton

> **Languages:** English | [简体中文](FluRotationButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A push button that rotates its icon continuously (or by a fixed angle) via `QPropertyAnimation`, typically used for refresh/spinner actions.

Inherits: `FluRotationButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluRotationButton.h"

auto* w = new FluRotationButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluRotationButton(QWidget* parent = nullptr)` | Constructor. |
| `FluRotationButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onTimeOut()` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setAwesomeType(FluAwesomeType awesomeType)` |
| `void setRotation(bool b)` |
| `void setReserveAngle(int reserveAngle)` |

## Styling

`FluRotationButton` loads `FluRotationButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluRotationButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
