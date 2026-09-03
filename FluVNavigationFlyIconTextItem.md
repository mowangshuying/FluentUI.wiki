# FluVNavigationFlyIconTextItem

> **Languages:** English | [简体中文](FluVNavigationFlyIconTextItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical navigation item that pops a flyout panel in compact mode instead of switching pages.

Inherits: `FluVNavigationFlyIconTextItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluVNavigationFlyIconTextItem.h"

auto* w = new FluVNavigationFlyIconTextItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationFlyIconTextItem(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void itemClicked(QString key)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setItemWidth(int width)` |
| `void setItemHeight(int height)` |
| `void setIconTextItems(std::vector<FluVNavigationIconTextItem*> items)` |
| `void adjustItemHeight()` |
| `void adjustItemWidth()` |

## Styling

`FluVNavigationFlyIconTextItem` loads `FluVNavigationFlyIconTextItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVNavigationFlyIconTextItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
