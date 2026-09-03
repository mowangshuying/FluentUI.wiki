# FluScrollDelegate

> **Languages:** English | [简体中文](FluScrollDelegate-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A helper `QObject` wiring a scroll area's gestures/wheel behavior to its content for smooth scrolling.

Inherits: `FluScrollDelegate` → `QObject`.

## Usage

```cpp
#include "controls/FluScrollDelegate.h"

auto* w = new FluScrollDelegate(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScrollDelegate(QAbstractScrollArea* scrollArea = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `FluScrollBar* getVerticalScrollBar()` |
| `FluScrollBar* getHorizontalScrollBar()` |

## Styling

`FluScrollDelegate` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
