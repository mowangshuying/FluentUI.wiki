# FluWidget

> **Languages:** English | [简体中文](FluWidget-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

The library base widget (`QWidget` subclass) providing theme-change wiring and common defaults; most composite controls derive from it.

Inherits: `FluWidget` → `QWidget`.

## Usage

```cpp
#include "controls/FluWidget.h"

auto* w = new FluWidget(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluWidget(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `qssFileName()` |
| `setQssByFileName(qss, this, m_theme)` |

### Public Methods
| Method |
|---|
| `return QString()` |

## Styling

`FluWidget` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
