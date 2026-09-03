# FluCalendarSelectYearView

> **Languages:** English | [简体中文](FluCalendarSelectYearView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The year-grid page of `FluCalendarView` (a 12-year span per page).

Inherits: `FluCalendarSelectYearView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluCalendarSelectYearView.h"

auto* w = new FluCalendarSelectYearView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarSelectYearView(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `FluCalendarItem* getItem(int index)` |
| `void setYears(int year, int month)` |
| `void updateStyleSheet()` |
| `void gotoPreYears()` |
| `void gotoNextYears()` |
| `void getRange(int year, int& startYear, int& endYear)` |

## Styling

`FluCalendarSelectYearView` loads `FluCalendarSelectYearView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCalendarSelectYearView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
