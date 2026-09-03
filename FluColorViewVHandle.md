# FluColorViewVHandle

> **Languages:** English | [简体中文](FluColorViewVHandle-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

The vertical drag handle of the color view hue strip.

Inherits: `FluColorViewVHandle` → `FluWidget`.

## Usage

```cpp
#include "controls/FluColorViewVHandle.h"

auto* w = new FluColorViewVHandle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluColorViewVHandle(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setFixedSize(int w, int h)` |
| `void setColor(QColor color)` |
| `QColor getColor()` |

## Styling

`FluColorViewVHandle` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
