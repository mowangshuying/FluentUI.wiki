# FluVNavigationItem

> **Languages:** English | [简体中文](FluVNavigationItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

Base class of vertical navigation rail items, defining shared state (selected, hover) and click behavior.

Inherits: `FluVNavigationItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluVNavigationItem.h"

auto* w = new FluVNavigationItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationItem(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setState(FluVNavigationState state)` |
| `FluVNavigationState getState()` |
| `void setParentView(FluVNavigationView* view)` |
| `FluVNavigationView* getParentView()` |
| `FluVNavigationFlyIconTextItem* getFlyItem()` |
| `void setParentFlyItem(FluVNavigationFlyIconTextItem* flyItem)` |
| `FluVNavigationItemType getItemType()` |
| `void setItemType(FluVNavigationItemType itemType)` |
| `virtual int getItemHeight()` |
| `virtual void setLong(bool isLong)` |
| `setFixedWidth(width)` |
| `setFixedHeight(height)` |
| `bool isLong()` |
| `QString getKey()` |
| `void setKey(QString key)` |

## Styling

`FluVNavigationItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
