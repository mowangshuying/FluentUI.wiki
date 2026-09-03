# FluCodeExpander

> **Languages:** English | [简体中文](FluCodeExpander-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A `FluExpander` subclass that collapses/expands a `FluCodeBox` sample block, used by Gallery display boxes (`setCodeByPath`).

Inherits: `FluCodeExpander` → `FluExpander`.

## Usage

```cpp
#include "controls/FluCodeExpander.h"

auto* w = new FluCodeExpander(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCodeExpander(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setCodeText(QString code)` |
| `void setCodeByPath(QString fileName)` |

## Styling

`FluCodeExpander` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
