# FluDisplayBoxEx

> **Languages:** English | [简体中文](FluDisplayBoxEx-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

An extended display box adding an extra content area on top of `FluDisplayBox`, for composite samples.

Inherits: `FluDisplayBoxEx` → `FluWidget`.

## Usage

```cpp
#include "controls/FluDisplayBoxEx.h"

auto* w = new FluDisplayBoxEx(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDisplayBoxEx(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setTitle(QString title)` |
| `QHBoxLayout* getBodyLayout()` |
| `QVBoxLayout* getBodyContentLayout()` |
| `QVBoxLayout* getBodyRightLayout()` |
| `FluCodeExpander* getCodeExpander()` |
| `void setCodeByPath(QString fileName)` |
| `void setBodyWidgetFixedHeight(int height)` |

## Styling

`FluDisplayBoxEx` loads `FluDisplayBoxEx.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDisplayBoxEx.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
