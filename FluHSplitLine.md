# FluHSplitLine

> **Languages:** English | [简体中文](FluHSplitLine-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A thin horizontal separator line widget.

Inherits: `FluHSplitLine` → `FluWidget`.

## Usage

```cpp
#include "controls/FluHSplitLine.h"

auto* w = new FluHSplitLine(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHSplitLine(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluHSplitLine` loads `FluHSplitLine.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHSplitLine.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
