# FluDockManager

> **Languages:** English | [简体中文](FluDockManager-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A dock manager integrating ADS (`ads::CDockManager`) with theme change handling for dockable panel layouts.

Inherits: `FluDockManager` → `ads::CDockManager`.

## Usage

```cpp
#include "controls/FluDockManager.h"

auto* w = new FluDockManager(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDockManager(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluDockManager` loads `FluDockManager.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDockManager.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
- [FluScrollArea](FluScrollArea)
