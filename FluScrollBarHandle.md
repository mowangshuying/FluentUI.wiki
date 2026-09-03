# FluScrollBarHandle

> **Languages:** English | [简体中文](FluScrollBarHandle-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

The draggable thumb of `FluScrollBar`; `thickness` and hover color are properties.

Inherits: `FluScrollBarHandle` → `QWidget`.

## Usage

```cpp
#include "controls/FluScrollBarHandle.h"

auto* w = new FluScrollBarHandle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScrollBarHandle(Qt::Orientation orientation, QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `thickness` | `int` | `getThickness` | `setThickness` | `` |
| `handleHoverColor` | `QColor` | `getHandleHoverColor` | `setHandleHoverColor` | `` |

### Public Methods
| Method |
|---|
| `update()` |
| `QColor getHandleHoverColor() const` |
| `void setHandleHoverColor(QColor color)` |
| `int getThickness() const` |
| `void setThickness(int t)` |
| `void setHovered(bool hovered)` |
| `bool isHovered() const` |

## Styling

`FluScrollBarHandle` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
