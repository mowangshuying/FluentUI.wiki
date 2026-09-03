# FluHNavigationFlyIconTextItem

> **Languages:** English | [简体中文](FluHNavigationFlyIconTextItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A horizontal navigation item that pops a flyout panel (icon + text list) instead of switching pages directly.

Inherits: `FluHNavigationFlyIconTextItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluHNavigationFlyIconTextItem.h"

auto* w = new FluHNavigationFlyIconTextItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationFlyIconTextItem(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void itemClose()` |
| `void itemSelected(QString key)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setIconTextItems(std::vector<FluHNavigationIconTextItem*> items, int parentWidth = 0)` |
| `void adjustItemWidth(int minWidth = 0)` |
| `void adjustItemHeight()` |
| `QVBoxLayout* getMainLayout()` |
| `FluVScrollView* getVScrollView()` |
| `void clearAllItemsSelectState()` |
| `void updateAllItemsStyleSheet()` |
| `void setNavView(FluHNavigationView* view)` |
| `FluHNavigationView* getNavView()` |
| `void getCloseByClickedItem(bool b)` |
| `bool setCloseByClickedItem()` |
| `emit itemClose()` |

## Styling

`FluHNavigationFlyIconTextItem` loads `FluHNavigationFlyIconTextItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHNavigationFlyIconTextItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
