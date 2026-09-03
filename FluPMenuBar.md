# FluPMenuBar

> **Languages:** English | [简体中文](FluPMenuBar-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A property-paintable menu bar: item colors for normal/selected/pressed/disabled states are exposed as Q_PROPERTY values instead of relying on QSS.

Inherits: `FluPMenuBar` → `QMenuBar`.

## Usage

```cpp
#include "controls/FluPMenuBar.h"

auto* w = new FluPMenuBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPMenuBar(QWidget *parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `ppMenuBarItemNormalBackgroundColor` | `QColor` | `getMenuBarItemNormalBackgroundColor` | `setMenuBarItemNormalBackgroundColor` | `` |
| `ppMenuBarItemSelectedBackgroundColor` | `QColor` | `getMenuBarItemSelectedBackgroundColor` | `setMenuBarItemSelectedBackgroundColor` | `` |
| `ppMenuBarItemPressedBackgroundColor` | `QColor` | `getMenuBarItemPressedBackgroundColor` | `setMenuBarItemPressedBackgroundColor` | `` |
| `ppMenuBarItemDisabledBackgroundColor` | `QColor` | `getMenuBarItemDisabledBackgroundColor` | `setMenuBarItemDisabledBackgroundColor` | `` |
| `ppMenuBarItemForegroundColor` | `QColor` | `getMenuBarItemForegroundColor` | `setMenuBarItemForegroundColor` | `` |
| `ppMenuBarItemIconWH` | `int` | `getMenuBarItemIconWH` | `setMenuBarItemIconWH` | `` |
| `ppMenuBarItemMargin` | `int` | `getMenuBarItemMargin` | `setMenuBarItemMargin` | `` |
| `ppMenuBarItemHeight` | `int` | `getMenuBarItemHeight` | `setMenuBarItemHeight` | `` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setPMenuBarFontSize(int size)` |
| `getMenuBarItemNormalBackgroundColor()` |
| `getMenuBarItemSelectedBackgroundColor()` |
| `getMenuBarItemPressedBackgroundColor()` |
| `getMenuBarItemDisabledBackgroundColor()` |
| `getMenuBarItemForegroundColor()` |
| `getMenuBarItemMargin()` |
| `getMenuBarItemIconWH()` |
| `getMenuBarItemHeight()` |
| `setMenuBarItemNormalBackgroundColor(color)` |
| `setMenuBarItemSelectedBackgroundColor(color)` |
| `setMenuBarItemPressedBackgroundColor(color)` |
| `setMenuBarItemDisabledBackgroundColor(color)` |
| `setMenuBarItemForegroundColor(color)` |
| `setMenuBarItemMargin(margin)` |
| `setMenuBarItemIconWH(iconWH)` |
| `setMenuBarItemHeight(height)` |

## Styling

`FluPMenuBar` loads `FluPMenuBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPMenuBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluHNavigationItem](FluHNavigationItem)
