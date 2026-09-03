# FluTimePickerAPView

> **Languages:** English | [简体中文](FluTimePickerAPView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The popup panel of `FluTimePickerAP` with hour/minute/AM-PM looping columns.

Inherits: `FluTimePickerAPView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTimePickerAPView.h"

auto* w = new FluTimePickerAPView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimePickerAPView(QWidget* parent = nullptr)` | Constructor. |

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
| `bool isAm()` |
| `void setAm(bool isAm)` |
| `void updateTime()` |
| `void setShadowEffect()` |

## Styling

`FluTimePickerAPView` loads `FluTimePickerAPView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTimePickerAPView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
