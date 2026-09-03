# FluPPushButton

> **Languages:** English | [简体中文](FluPPushButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A fully property-paintable push button: background, border, bottom-border and text colors are exposed as `QColor` Q_PROPERTY values, enabling per-instance palette overrides without QSS.

Inherits: `FluPPushButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluPPushButton.h"

auto* w = new FluPPushButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPPushButton(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `ppBackgroundColor` | `QColor` | `getBackgroundColor` | `setBackgroundColor` | `` |
| `ppBorderColor` | `QColor` | `getBorderColor` | `setBorderColor` | `` |
| `ppBottomBorderColor` | `QColor` | `getBottomBorderColor` | `setBottomBorderColor` | `` |
| `ppTextColor` | `QColor` | `getTextColor` | `setTextColor` | `` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QColor getBackgroundColor()` |
| `void setBackgroundColor(QColor color)` |
| `QColor getBorderColor()` |
| `void setBorderColor(QColor color)` |
| `QColor getBottomBorderColor()` |
| `void setBottomBorderColor(QColor color)` |
| `QColor getTextColor()` |
| `void setTextColor(QColor color)` |

## Styling

`FluPPushButton` loads `FluPPushButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPPushButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
