# FluVSplitLine

> **Languages:** English | [简体中文](FluVSplitLine-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A thin vertical separator line widget.

Inherits: `FluVSplitLine` → `FluWidget`.

## Usage

```cpp
#include "controls/FluVSplitLine.h"

auto* w = new FluVSplitLine(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVSplitLine(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluVSplitLine` loads `FluVSplitLine.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVSplitLine.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
