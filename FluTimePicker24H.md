# FluTimePicker24H

> **Languages:** English | [简体中文](FluTimePicker24H-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A 24-hour time picker composed of hour / minute `FluLoopView` columns.

Inherits: `FluTimePicker24H` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTimePicker24H.h"

auto* w = new FluTimePicker24H(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimePicker24H(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluTimePicker24H` loads `FluTimePicker24H.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTimePicker24H.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
