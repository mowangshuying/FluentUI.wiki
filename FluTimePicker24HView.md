# FluTimePicker24HView

> **Languages:** English | [简体中文](FluTimePicker24HView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The popup panel of `FluTimePicker24H` with looping hour/minute columns and confirm/cancel buttons.

Inherits: `FluTimePicker24HView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTimePicker24HView.h"

auto* w = new FluTimePicker24HView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimePicker24HView(QWidget* parent = nullptr)` | Constructor. |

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
| `int getHour()` |
| `int getMinute()` |
| `void setHour(int hour)` |
| `void setMinute(int minute)` |
| `void updateTime()` |
| `void setShadowEffect()` |

## Styling

`FluTimePicker24HView` loads `FluTimePicker24HView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTimePicker24HView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
