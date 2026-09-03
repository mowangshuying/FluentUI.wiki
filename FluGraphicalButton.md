# FluGraphicalButton

> **Languages:** English | [简体中文](FluGraphicalButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A button whose visual is driven by an image/pixmap instead of QSS background, useful for icon-artwork buttons. Hover/pressed feedback is provided by opacity and transform changes.

Inherits: `FluGraphicalButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluGraphicalButton.h"

auto* w = new FluGraphicalButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluGraphicalButton(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluGraphicalButton` loads `FluGraphicalButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluGraphicalButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
