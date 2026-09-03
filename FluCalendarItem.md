# FluCalendarItem

> **Languages:** English | [简体中文](FluCalendarItem-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A single day cell (`QLabel` based) inside the calendar day grid, handling normal/hover/selected/today visual states.

Inherits: `FluCalendarItem` → `QLabel`.

## Usage

```cpp
#include "controls/FluCalendarItem.h"

auto* w = new FluCalendarItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCalendarItem(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Methods
| Method |
|---|
| `void setInfoText(QString infoText)` |
| `void setViewState(FluCalendarViewState viewState)` |
| `FluCalendarViewState getViewState()` |
| `QDate getCurDate()` |
| `void setCurDate(QDate curDate)` |

## Styling

`FluCalendarItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
