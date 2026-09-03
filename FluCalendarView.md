# FluCalendarView

> **Languages:** English | [简体中文](FluCalendarView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A calendar panel switching between day / month / year selection views (`FluCalendarSelectDayView`, `...MonthView`, `...YearView`) with a `FluCalendarViewTitle` header.

Inherits: `FluCalendarView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluCalendarView.h"

auto* w = new FluCalendarView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarView(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void selectedDate(QDate date)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void switchSelectViewState(FluCalendarViewState state)` |
| `void switchSelectDayView()` |
| `void switchSelectMonthView()` |
| `void switchSelectYearView()` |
| `FluCalendarSelectDayView* getSelectDayView()` |
| `FluCalendarSelectMonthView* getSelectMonthView()` |
| `FluCalendarSelectYearView* getSelectYearView()` |
| `FluCalendarViewTitle* getViewTitle()` |
| `QDate getCurDate()` |
| `void setCurDate(QDate date)` |
| `FluCalendarViewState getViewState()` |
| `void setViewState(FluCalendarViewState viewState)` |

## Styling

`FluCalendarView` loads `FluCalendarView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCalendarView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
