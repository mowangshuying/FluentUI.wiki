# FluColorPickerButton

> **Languages:** English | [简体中文](FluColorPickerButton-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A color picker entry button displaying the selected color swatch, paired with `FluColorView`.

Inherits: `FluColorPickerButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluColorPickerButton.h"

auto* w = new FluColorPickerButton(this);
```

## API
### Signals
| Signal |
|---|
| `void colorChanged(QColor color)` |

### Public Slots
| Slot |
|---|
| `setColor(m_color)` |

### Public Methods
| Method |
|---|
| `setFixedSize(30, 30)` |
| `onThemeChanged()` |
| `showColorFlyout()` |

## Styling

`FluColorPickerButton` loads `FluColorPickerButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluColorPickerButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
