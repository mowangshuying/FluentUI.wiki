# FluBorder

> **Languages:** English | [简体中文](FluBorder-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A `QLabel`-based bordered container whose border/background colors and width are tunable via `updateProperty()`.

Inherits: `FluBorder` → `QLabel`.

## Usage

```cpp
#include "controls/FluBorder.h"

auto* w = new FluBorder(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluBorder(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void updateProperty(QString textColor, QString bgColor, QString borderWidth, QString borderColor)` |
| `void setBackGroundColor(QColor bgColor)` |
| `void setBorderWidth(int width)` |
| `void setBorderColor(QColor borderColor)` |
| `void setTextColor(QColor textColor)` |
| `bool isTransparentBackground()` |

## Styling

`FluBorder` loads `FluBorder.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluBorder.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
