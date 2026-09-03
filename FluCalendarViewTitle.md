# FluCalendarViewTitle

> **Languages:** English | [简体中文](FluCalendarViewTitle-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The header of `FluCalendarView` showing the current month/year and hosting previous/next month navigation buttons.

Inherits: `FluCalendarViewTitle` → `FluWidget`.

## Usage

```cpp
#include "controls/FluCalendarViewTitle.h"

auto* w = new FluCalendarViewTitle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarViewTitle(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `FluPushButton* getYearMonthButton()` |
| `FluIconButton* getNextButton()` |
| `FluIconButton* getPreviousButton()` |
| `void setYearMonth(int year, int month)` |

## Styling

`FluCalendarViewTitle` loads `FluCalendarViewTitle.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCalendarViewTitle.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
