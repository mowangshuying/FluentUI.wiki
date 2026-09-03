# FluTriangle

> **Languages:** English | [简体中文](FluTriangle-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A custom-painted triangle widget (orientation via `FluTriangleOrient` enum: top/bottom/left/right), used for tooltip/flyout arrows.

Inherits: `FluTriangle` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTriangle.h"

auto* w = new FluTriangle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTriangle(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `QList<QPoint> getPointsByOrient(FluTriangleOrient orient)` |

## Styling

`FluTriangle` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
