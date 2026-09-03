# FluDoubleSpinBox

> **Languages:** English | [简体中文](FluDoubleSpinBox-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A floating-point spin box based on `QDoubleSpinBox` with Fluent styling.

Inherits: `FluDoubleSpinBox` → `QDoubleSpinBox`.

## Usage

```cpp
#include "controls/FluDoubleSpinBox.h"

auto* w = new FluDoubleSpinBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDoubleSpinBox(QWidget* parent = nullptr)` | Constructor. |

## Styling

`FluDoubleSpinBox` loads `FluDoubleSpinBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDoubleSpinBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
