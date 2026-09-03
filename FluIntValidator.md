# FluIntValidator

> **Languages:** English | [简体中文](FluIntValidator-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A `QIntValidator` subclass used by numeric line edits to restrict input to integer ranges.

Inherits: `FluIntValidator` → `QIntValidator`.

## Usage

```cpp
#include "controls/FluIntValidator.h"

auto* w = new FluIntValidator(this);
```

## API
### Public Methods
| Method |
|---|
| `validate(input, pos)` |

## Styling

`FluIntValidator` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
