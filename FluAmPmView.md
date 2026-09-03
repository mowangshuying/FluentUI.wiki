# FluAmPmView

> **Languages:** English | [简体中文](FluAmPmView-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical looping selector presenting AM / PM values, used inside `FluTimePickerAP`.

Inherits: `FluAmPmView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluAmPmView.h"

auto* w = new FluAmPmView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluAmPmView(int fixedWidth = 80, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void currentItemChanged()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QString getCurrentText()` |
| `void setAmPm(QString am, QString pm)` |
| `bool isAm()` |
| `void setAm(bool bAm)` |
| `void scrollUp()` |
| `void scrollDown()` |

## Styling

`FluAmPmView` loads `FluAmPmView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluAmPmView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
