# FluColorViewHHandle

> **Languages:** English | [简体中文](FluColorViewHHandle-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

The horizontal drag handle of the color view gradient area.

Inherits: `FluColorViewHHandle` → `FluWidget`.

## Usage

```cpp
#include "controls/FluColorViewHHandle.h"

auto* w = new FluColorViewHHandle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluColorViewHHandle(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void colorChanged(QColor color)` |
| `void valueChanged(float percentage)` |
| `void pressed()` |

### Public Methods
| Method |
|---|
| `void setMaxValue(int value)` |
| `int getMaxValue()` |
| `void setMinValue(int value)` |
| `int getMinValue()` |
| `float getValue()` |
| `void setValue(float value)` |
| `void updateValueByMouseOperation(int xPosition, bool shouldEmitSignal = true)` |
| `void setFixedSize(int w, int h)` |
| `void setColor(QColor color, bool bEmitSignal = true)` |
| `QColor getColor()` |

## Styling

`FluColorViewHHandle` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
