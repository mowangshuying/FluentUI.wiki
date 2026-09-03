# FluHNavigationItem

> **Languages:** English | [简体中文](FluHNavigationItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

Base class of horizontal navigation bar items, defining shared state (selected, hover) and key handling.

Inherits: `FluHNavigationItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluHNavigationItem.h"

auto* w = new FluHNavigationItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationItem(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setParentView(FluHNavigationView* view)` |
| `FluHNavigationView* getParentView()` |
| `FluHNavigationItemType getItemType()` |
| `void setItemType(FluHNavigationItemType itemType)` |

## Styling

`FluHNavigationItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
