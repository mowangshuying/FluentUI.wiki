# FluDisplayBox

> **Languages:** English | [简体中文](FluDisplayBox-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A Gallery sample container: title + description + live widget area + a `FluCodeExpander` for the sample source; `setCodeByPath()` loads the code sample.

Inherits: `FluDisplayBox` → `FluWidget`.

## Usage

```cpp
#include "controls/FluDisplayBox.h"

auto* w = new FluDisplayBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDisplayBox(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setTitle(QString title)` |
| `QVBoxLayout* getBodyLayout()` |
| `QWidget* getBodyWidget()` |
| `FluCodeExpander* getCodeExpander()` |
| `void setCodeByPath(QString fileName)` |
| `void setBodyWidgetFixedHeight(int height)` |

## Styling

`FluDisplayBox` loads `FluDisplayBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDisplayBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
