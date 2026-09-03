# FluPMenu

> **Languages:** English | [简体中文](FluPMenu-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A fully property-paintable menu: background, border, item normal/selected/pressed/disabled colors are exposed as Q_PROPERTY values.

Inherits: `FluPMenu` → `QMenu`.

## Usage

```cpp
#include "controls/FluPMenu.h"

auto* w = new FluPMenu(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPMenu(QWidget *parent = nullptr)` | Constructor. |
| `FluPMenu(const QString &title, QWidget *parent = nullptr)` | Constructor. |
| `new FluPMenu(title, this)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `ppMenuBackgroundColor` | `QColor` | `getMenuBackgroundColor` | `setMenuBackgroundColor` | `` |
| `ppMenuBorderColor` | `QColor` | `getMenuBorderColor` | `setMenuBorderColor` | `` |
| `ppMenuItemNormalBackgroundColor` | `QColor` | `getMenuItemNormalBackgroundColor` | `setMenuItemNormalBackgroundColor` | `` |
| `ppMenuItemSelectedBackgroundColor` | `QColor` | `getMenuItemSelectedBackgroundColor` | `setMenuItemSelectedBackgroundColor` | `` |
| `ppMenuItemDisabledBackgroundColor` | `QColor` | `getMenuItemDisabledBackgroundColor` | `setMenuItemDisabledBackgroundColor` | `` |
| `ppMenuItemForegroundColor` | `QColor` | `getMenuItemForegroundColor` | `setMenuItemForegroundColor` | `` |
| `ppMenuItemDisabledForegroundColor` | `QColor` | `getMenuItemDisabledForegroundColor` | `setMenuItemDisabledForegroundColor` | `` |
| `ppMenuItemSpacing` | `int` | `getMenuItemSpacing` | `setMenuItemSpacing` | `` |
| `ppMenuItemIconWH` | `int` | `getMenuItemIconWH` | `setMenuItemIconWH` | `` |
| `ppMenuItemHeight` | `int` | `getMenuItemHeight` | `setMenuItemHeight` | `` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `getMenuBackgroundColor()` |
| `setMenuBackgroundColor(color)` |
| `getMenuBorderColor()` |
| `setMenuBorderColor(color)` |
| `getMenuItemNormalBackgroundColor()` |
| `setMenuItemNormalBackgroundColor(color)` |
| `getMenuItemSelectedBackgroundColor()` |
| `setMenuItemSelectedBackgroundColor(color)` |
| `getMenuItemDisabledBackgroundColor()` |
| `setMenuItemDisabledBackgroundColor(color)` |
| `getMenuItemForegroundColor()` |
| `setMenuItemForegroundColor(color)` |
| `getMenuItemDisabledForegroundColor()` |
| `setMenuItemDisabledForegroundColor(color)` |
| `getMenuItemSpacing()` |
| `setMenuItemSpacing(spacing)` |
| `getMenuItemIconWH()` |
| `setMenuItemIconWH(iconWH)` |
| `getMenuItemHeight()` |
| `setMenuItemHeight(height)` |
| `addMenu(menu)` |

## Styling

`FluPMenu` loads `FluPMenu.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPMenu.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluRoundMenuView](FluRoundMenuView)
- [FluToolTip](FluToolTip)
