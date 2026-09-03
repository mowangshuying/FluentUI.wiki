# FluVNavigationMenuItem

> **Languages:** English | [简体中文](FluVNavigationMenuItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A menu-style group item of the vertical navigation rail that expands sub-items.

Inherits: `FluVNavigationMenuItem` → `FluVNavigationItem`.

## Usage

```cpp
#include "controls/FluVNavigationMenuItem.h"

auto* w = new FluVNavigationMenuItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationMenuItem(QWidget *parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void menuItemClicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setItemWidth(int width)` |
| `void setItemHeight(int height)` |

## Styling

`FluVNavigationMenuItem` loads `FluVNavigationMenuItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVNavigationMenuItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
