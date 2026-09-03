# FluLabel

> **Languages:** English | [简体中文](FluLabel-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A `QLabel` subclass applying Fluent font/color defaults.

Inherits: `FluLabel` → `QLabel`.

## Usage

```cpp
#include "controls/FluLabel.h"

auto* w = new FluLabel(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluLabel(QWidget* parent = nullptr)` | Constructor. |
| `FluLabel(FluLabelStyle style, QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setLabelStyle(FluLabelStyle style)` |

## Styling

`FluLabel` loads `FluLabel.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluLabel.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
