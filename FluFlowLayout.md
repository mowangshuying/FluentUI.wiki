# FluFlowLayout

> **Languages:** English | [简体中文](FluFlowLayout-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A flow `QLayout` arranging child widgets left-to-right and wrapping to the next line when width runs out.

Inherits: `FluFlowLayout` → `QLayout`.

## Usage

```cpp
#include "controls/FluFlowLayout.h"

auto* w = new FluFlowLayout(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluFlowLayout(QWidget *parent, int margin = -1, int hSpacing = -1, int vSpacing = -1)` | Constructor. |
| `explicit FluFlowLayout(int margin = -1, int hSpacing = -1, int vSpacing = -1)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addItem(QLayoutItem *item) override` |
| `void setSpacing(int hSpace, int vSpace)` |
| `int horizontalSpacing() const` |
| `int verticalSpacing() const` |
| `Qt::Orientations expandingDirections() const override` |
| `bool hasHeightForWidth() const override` |
| `int heightForWidth(int) const override` |
| `int count() const override` |
| `itemAt(int index) const override` |
| `QSize minimumSize() const override` |
| `void setGeometry(const QRect &rect) override` |
| `QSize sizeHint() const override` |
| `takeAt(int index) override` |
| `void removeAllWidgets()` |

## Styling

`FluFlowLayout` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
- [FluScrollArea](FluScrollArea)
