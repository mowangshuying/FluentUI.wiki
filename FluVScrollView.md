# FluVScrollView

> **Languages:** English | [简体中文](FluVScrollView-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical scroll view built on `FluScrollArea`, the standard scrollable page container used by Gallery pages.

Inherits: `FluVScrollView` → `FluScrollArea`.

## Usage

```cpp
#include "controls/FluVScrollView.h"

auto* w = new FluVScrollView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVScrollView(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QVBoxLayout* getMainLayout()` |
| `void addSpacing(int size)` |
| `void setSpacing(int spacing)` |
| `void setAlignment(Qt::Alignment alignment)` |

## Styling

`FluVScrollView` loads `FluVScrollView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVScrollView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluFWScrollView](FluFWScrollView)
- [FluScrollArea](FluScrollArea)
