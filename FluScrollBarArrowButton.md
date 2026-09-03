# FluScrollBarArrowButton

> **Languages:** English | [简体中文](FluScrollBarArrowButton-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

The arrow step buttons at both ends of `FluScrollBar`, with normal/hover/boundary color states.

Inherits: `FluScrollBarArrowButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluScrollBarArrowButton.h"

auto* w = new FluScrollBarArrowButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScrollBarArrowButton(FluScrollBarArrowButtonType type = FluScrollBarArrowButtonType::ArrowUp, QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `normalColor` | `QColor` | `getNormalColor` | `setNormalColor` | `` |
| `hoverColor` | `QColor` | `getHoverColor` | `setHoverColor` | `` |
| `boundaryColor` | `QColor` | `getBoundaryColor` | `setBoundaryColor` | `` |

### Public Methods
| Method |
|---|
| `FluAwesomeType getIconTypeByArrowType(FluScrollBarArrowButtonType type)` |
| `void setAtBoundary(bool atBoundary)` |
| `bool isAtBoundary() const` |
| `QColor getNormalColor() const` |
| `void setNormalColor(QColor color)` |
| `QColor getHoverColor() const` |
| `void setHoverColor(QColor color)` |
| `QColor getBoundaryColor() const` |
| `void setBoundaryColor(QColor color)` |

## Styling

`FluScrollBarArrowButton` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
