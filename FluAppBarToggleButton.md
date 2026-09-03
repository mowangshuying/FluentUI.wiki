# FluAppBarToggleButton

> **Languages:** English | [简体中文](FluAppBarToggleButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A checkable app-bar item with icon + label that stays highlighted while toggled on, the toggle counterpart of `FluAppBarButton`.

Inherits: `FluAppBarToggleButton` → `FluWidget`.

## Usage

```cpp
#include "controls/FluAppBarToggleButton.h"

auto* w = new FluAppBarToggleButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluAppBarToggleButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void updateIcon()` |
| `void setAwesomeType(FluAwesomeType awesomeType)` |
| `FluAwesomeType getAwesomeType()` |
| `void setText(QString text)` |
| `QString getText()` |
| `void setToggled(bool isToggled)` |
| `bool getToggled()` |
| `void setEnabled(bool enabled)` |

## Styling

`FluAppBarToggleButton` loads `FluAppBarToggleButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluAppBarToggleButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
