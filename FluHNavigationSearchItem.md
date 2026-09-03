# FluHNavigationSearchItem

> **Languages:** English | [简体中文](FluHNavigationSearchItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A search-box item embedded in the horizontal navigation bar.

Inherits: `FluHNavigationSearchItem` → `FluHNavigationItem`.

## Usage

```cpp
#include "controls/FluHNavigationSearchItem.h"

auto* w = new FluHNavigationSearchItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationSearchItem(QWidget* parent = nullptr)` | Constructor. |

## Styling

`FluHNavigationSearchItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
