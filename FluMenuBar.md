# FluMenuBar

> **Languages:** English | [简体中文](FluMenuBar-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A `QMenuBar` restyled with Fluent QSS for menu-bar usage.

Inherits: `FluMenuBar` → `QMenuBar`.

## Usage

```cpp
#include "controls/FluMenuBar.h"

auto* w = new FluMenuBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMenuBar(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluMenuBar` loads `FluMenuBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluMenuBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluPMenuBar](FluPMenuBar)
- [FluHNavigationItem](FluHNavigationItem)
