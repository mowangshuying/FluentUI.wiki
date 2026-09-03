# FluColorViewGradient

> **Languages:** English | [简体中文](FluColorViewGradient-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

The saturation/value gradient area inside `FluColorView`, with a draggable selector handle.

Inherits: `FluColorViewGradient` → `FluWidget`.

## Usage

```cpp
#include "controls/FluColorViewGradient.h"

auto* w = new FluColorViewGradient(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluColorViewGradient(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void colorChanged(QColor color)` |

### Public Methods
| Method |
|---|
| `void setFixedSize(int w, int h)` |
| `void setColor(QColor color)` |
| `QColor getColor()` |
| `bool findColor(QColor color, QPoint& point)` |
| `bool isCloseTo(int target, int current, int radius)` |
| `void circleMoveToPoint(QColor color)` |

## Styling

`FluColorViewGradient` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
