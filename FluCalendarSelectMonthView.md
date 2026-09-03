# FluCalendarSelectMonthView

> **Languages:** English | [简体中文](FluCalendarSelectMonthView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The month-grid page of `FluCalendarView` (12 month tiles).

Inherits: `FluCalendarSelectMonthView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluCalendarSelectMonthView.h"

auto* w = new FluCalendarSelectMonthView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarSelectMonthView(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setYearMonth(int year, int month)` |
| `void updateStyleSheet()` |
| `QDate getPreYear()` |
| `QDate getNextYear()` |
| `void gotoPreYear()` |
| `void gotoNextYear()` |
| `FluCalendarItem* getItem(int index)` |

## Styling

`FluCalendarSelectMonthView` loads `FluCalendarSelectMonthView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCalendarSelectMonthView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
