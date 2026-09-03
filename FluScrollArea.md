# FluScrollArea

> **Languages:** English | [简体中文](FluScrollArea-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A `QScrollArea` base applying Fluent scrollbar styling and viewport settings shared by the scroll view family.

Inherits: `FluScrollArea` → `QScrollArea`.

## Usage

```cpp
#include "controls/FluScrollArea.h"

auto* w = new FluScrollArea(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScrollArea(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void hideVScrollBar()` |
| `void hideHScrollBar()` |

## Styling

`FluScrollArea` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
