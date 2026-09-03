# FluStar

> **Languages:** English | [简体中文](FluStar-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A star glyph label used by `FluRatingControl`, switchable between empty and solid states.

Inherits: `FluStar` → `QLabel`.

## Usage

```cpp
#include "controls/FluStar.h"

auto* w = new FluStar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluStar(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setEmptyStar()` |
| `void setSolidStar()` |

## Styling

`FluStar` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluTriangle](FluTriangle)
