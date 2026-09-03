# FluTextEditWrap

> **Languages:** English | [简体中文](FluTextEditWrap-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A wrapper around `FluTextEdit` that adds a surrounding Fluent card/border and optional title, used in settings-style pages.

Inherits: `FluTextEditWrap` → `QWidget`.

## Usage

```cpp
#include "controls/FluTextEditWrap.h"

auto* w = new FluTextEditWrap(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTextEditWrap(FluTextEdit* parent = nullptr)` | Constructor. |

## Styling

`FluTextEditWrap` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluAutoSuggestBox](FluAutoSuggestBox)
