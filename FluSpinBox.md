# FluSpinBox

> **Languages:** English | [简体中文](FluSpinBox-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

An integer spin box based on `QSpinBox` restyled with Fluent QSS and themed up/down buttons.

Inherits: `FluSpinBox` → `QSpinBox`.

## Usage

```cpp
#include "controls/FluSpinBox.h"

auto* w = new FluSpinBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSpinBox(QWidget* parent = nullptr)` | Constructor. |

## Styling

`FluSpinBox` loads `FluSpinBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSpinBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
