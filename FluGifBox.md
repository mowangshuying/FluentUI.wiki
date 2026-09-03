# FluGifBox

> **Languages:** English | [简体中文](FluGifBox-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A `QLabel` wrapper playing an animated GIF via `QMovie`, with separate light/dark GIF paths switched on theme change.

Inherits: `FluGifBox` → `QLabel`.

## Usage

```cpp
#include "controls/FluGifBox.h"

auto* w = new FluGifBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluGifBox(QString lightGifPath, QString darkGifPath, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setFixedSize(int h, int w)` |

## Styling

`FluGifBox` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
- [FluTriangle](FluTriangle)
