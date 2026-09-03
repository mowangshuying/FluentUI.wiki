# FluAppBarButton

> **Languages:** English | [简体中文](FluAppBarButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

An app-bar item combining a `FluAwesomeType` icon and a text label, designed for `FluCommandBar`-style toolbars. Supports normal/hover/pressed/disabled visual states.

Inherits: `FluAppBarButton` → `FluWidget`.

## Usage

```cpp
#include "controls/FluAppBarButton.h"

auto* w = new FluAppBarButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluAppBarButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | Constructor. |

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
| `void setAwesomeType(FluAwesomeType awesomeType)` |
| `FluAwesomeType getAwesomeType()` |
| `void setText(QString text)` |
| `QString getText()` |
| `void setShortCut(QKeySequence keySequence)` |
| `void setEnabled(bool enabled)` |

## Styling

`FluAppBarButton` loads `FluAppBarButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluAppBarButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
