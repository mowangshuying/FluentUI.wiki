# FluDatePickerView

> **Languages:** English | [简体中文](FluDatePickerView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The popup panel of `FluDatePicker` hosting the three looping columns and confirm/cancel buttons.

Inherits: `FluDatePickerView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluDatePickerView.h"

auto* w = new FluDatePickerView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDatePickerView(QWidget* parent = nullptr)` | Constructor. |
| `FluDatePickerView(bool isYMD, QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `maskBackgroundColorEx` | `QColor` | `getMaskBackgroundColorEx` | `setMaskBackgroundColorEx` | `` |
| `maskTextColorEx` | `QColor` | `getMaskTextColorEx` | `setMaskTextColorEx` | `` |

### Signals
| Signal |
|---|
| `void clickedOk()` |
| `void clickedCancel()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `setBackgroundColorEx(color)` |
| `getBackgroundColorEx()` |
| `setTextColorEx(color)` |
| `getTextColorEx()` |
| `int getMonth()` |
| `int getDay()` |
| `int getYear()` |
| `void setMonth(int month)` |
| `void setDay(int day)` |
| `void setYear(int year)` |
| `void updateTime()` |
| `int getMonthDays(int year, int month)` |
| `void setShadowEffect()` |

## Styling

`FluDatePickerView` loads `FluDatePickerView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDatePickerView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
