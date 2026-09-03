# FluHScrollView

> **Languages:** English | [简体中文](FluHScrollView-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A horizontal `QScrollArea` with styled scrollbar for horizontally scrollable content strips.

Inherits: `FluHScrollView` → `QScrollArea`.

## Usage

```cpp
#include "controls/FluHScrollView.h"

auto* w = new FluHScrollView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHScrollView(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QHBoxLayout* getMainLayout()` |

## Styling

`FluHScrollView` loads `FluHScrollView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHScrollView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
- [FluScrollArea](FluScrollArea)
