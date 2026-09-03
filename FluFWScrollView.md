# FluFWScrollView

> **Languages:** English | [简体中文](FluFWScrollView-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A free-wrap scroll view (`FluScrollArea` based) allowing content to flow in both directions.

Inherits: `FluFWScrollView` → `FluScrollArea`.

## Usage

```cpp
#include "controls/FluFWScrollView.h"

auto* w = new FluFWScrollView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluFWScrollView(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `FluFlowLayout* getMainLayout()` |
| `void addWidget(QWidget* widget)` |
| `void setAlignment(Qt::Alignment alignment)` |

## Styling

`FluFWScrollView` loads `FluFWScrollView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluFWScrollView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluScrollArea](FluScrollArea)
