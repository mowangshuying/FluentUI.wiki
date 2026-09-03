# FluImageBox

> **Languages:** English | [简体中文](FluImageBox-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

An image display widget that scales a pixmap to fit while keeping aspect ratio, with theme-aware placeholder handling.

Inherits: `FluImageBox` → `FluWidget`.

## Usage

```cpp
#include "controls/FluImageBox.h"

auto* w = new FluImageBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluImageBox(QWidget* parent = nullptr)` | Constructor. |
| `FluImageBox(QPixmap pixmap, QWidget* parent = nullptr)` | Constructor. |

## Styling

`FluImageBox` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
- [FluTriangle](FluTriangle)
