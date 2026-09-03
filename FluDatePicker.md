# FluDatePicker

> **Languages:** English | [简体中文](FluDatePicker-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A date picker composed of month / day / year `FluLoopView` columns; expanding shows the looping selector columns and commits the chosen date on confirm.

Inherits: `FluDatePicker` → `FluWidget`.

## Usage

```cpp
#include "controls/FluDatePicker.h"

auto* w = new FluDatePicker(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDatePicker(QWidget* parent = nullptr)` | Constructor. |
| `FluDatePicker(bool isYMD, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluDatePicker` loads `FluDatePicker.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDatePicker.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
