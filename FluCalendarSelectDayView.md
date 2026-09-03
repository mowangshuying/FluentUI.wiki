# FluCalendarSelectDayView

> **Languages:** English | [简体中文](FluCalendarSelectDayView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The day-grid page of `FluCalendarView` (7-column weekday grid of `FluCalendarItem`).

Inherits: `FluCalendarSelectDayView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluCalendarSelectDayView.h"

auto* w = new FluCalendarSelectDayView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarSelectDayView(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void gotoNextMonth()` |
| `void gotoPreMonth()` |
| `QDate getCurMonth()` |
| `void setParentView(FluCalendarView* view)` |
| `FluCalendarViewWeakTitle* getWeekTitle()` |
| `FluCalendarMonthView* getMonthView()` |

## Styling

`FluCalendarSelectDayView` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
