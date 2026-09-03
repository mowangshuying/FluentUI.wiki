# FluVNavigationIndicator

> **Languages:** English | [简体中文](FluVNavigationIndicator-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

The sliding selection indicator of the vertical navigation rail.

Inherits: `FluVNavigationIndicator` → `QWidget`.

## Usage

```cpp
#include "controls/FluVNavigationIndicator.h"

auto* w = new FluVNavigationIndicator(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationIndicator(QWidget *parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `indicatorHeight` | `int` | `indicatorHeight` | `setIndicatorHeight` | `` |

### Public Methods
| Method |
|---|
| `bool isSelected() const` |
| `void setSelected(bool b)` |
| `int indicatorHeight() const` |
| `void setIndicatorHeight(int h)` |

## Styling

`FluVNavigationIndicator` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
