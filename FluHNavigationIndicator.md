# FluHNavigationIndicator

> **Languages:** English | [简体中文](FluHNavigationIndicator-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

The sliding selection indicator of the horizontal navigation bar; `indicatorWidth` property controls its width.

Inherits: `FluHNavigationIndicator` → `QWidget`.

## Usage

```cpp
#include "controls/FluHNavigationIndicator.h"

auto* w = new FluHNavigationIndicator(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationIndicator(QWidget *parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `indicatorWidth` | `int` | `indicatorWidth` | `setIndicatorWidth` | `` |

### Public Methods
| Method |
|---|
| `bool isSelected() const` |
| `void setSelected(bool b)` |
| `int indicatorWidth() const` |
| `void setIndicatorWidth(int w)` |
| `void animateSelect(bool selected)` |

## Styling

`FluHNavigationIndicator` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
