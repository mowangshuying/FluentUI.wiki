# FluColorButton

> **Languages:** English | [简体中文](FluColorButton-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A button showing its current color as the swatch background; opens a color flyout/dialog to change it.

Inherits: `FluColorButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluColorButton.h"

auto* w = new FluColorButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluColorButton(QColor backgroundColor, QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `QColor getBackgroundColor()` |

## Styling

`FluColorButton` loads `FluColorButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluColorButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
