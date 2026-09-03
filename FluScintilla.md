# FluScintilla

> **Languages:** English | [简体中文](FluScintilla-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A code editor based on QScintilla (`QsciScintilla`) with theme-synced lexer colors, used by `FluCodeBox`.

Inherits: `FluScintilla` → `QsciScintilla`.

## Usage

```cpp
#include "controls/FluScintilla.h"

auto* w = new FluScintilla(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScintilla(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluScintilla` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
- [FluTriangle](FluTriangle)
