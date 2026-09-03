# FluCalendarDatePicker

> **Languages:** English | [简体中文](FluCalendarDatePicker-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A button-styled entry that shows the selected date and opens `FluCalendarView` to pick a new one.

Inherits: `FluCalendarDatePicker` → `QPushButton`.

## Usage

```cpp
#include "controls/FluCalendarDatePicker.h"

auto* w = new FluCalendarDatePicker(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarDatePicker(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void selectedDate(QDate date)` |

### Public Slots
| Slot |
|---|
| `void onClicked()` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QDate getCurDate()` |
| `void setCurDate(QDate date)` |

## Styling

`FluCalendarDatePicker` loads `FluCalendarDatePicker.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCalendarDatePicker.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
