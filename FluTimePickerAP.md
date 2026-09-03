# FluTimePickerAP

> **Languages:** English | [简体中文](FluTimePickerAP-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A 12-hour time picker with AM/PM column, composed of hour / minute `FluLoopView` columns plus a `FluAmPmView`.

Inherits: `FluTimePickerAP` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTimePickerAP.h"

auto* w = new FluTimePickerAP(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimePickerAP(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluTimePickerAP` loads `FluTimePickerAP.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTimePickerAP.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
