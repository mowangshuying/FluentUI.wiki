# FluScrollBarTrunk

> **Languages:** English | [简体中文](FluScrollBarTrunk-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

The track (background groove) part of `FluScrollBar`.

Inherits: `FluScrollBarTrunk` → `QWidget`.

## Usage

```cpp
#include "controls/FluScrollBarTrunk.h"

auto* w = new FluScrollBarTrunk(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScrollBarTrunk(Qt::Orientation orientation = Qt::Orientation::Vertical, QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void init(Qt::Orientation orientation)` |
| `void initVertical(Qt::Orientation orientation)` |
| `void initHorizontal(Qt::Orientation orientation)` |
| `void initOpacityAnimation()` |
| `FluScrollBarArrowButton* getPreButton()` |
| `FluScrollBarArrowButton* getLstButton()` |
| `void setTrunkBackgroundColor(QColor color)` |
| `QColor getTrunkBackgroundColor()` |
| `void expandTrunk()` |
| `void collapseTrunk()` |
| `void drawTrunkBackground(QPainter* painter)` |

## Styling

`FluScrollBarTrunk` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
