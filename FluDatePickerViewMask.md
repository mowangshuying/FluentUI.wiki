# FluDatePickerViewMask

> **Languages:** English | [简体中文](FluDatePickerViewMask-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The semi-transparent mask layer behind `FluDatePickerView` that captures outside clicks to dismiss the popup.

Inherits: `FluDatePickerViewMask` → `QWidget`.

## Usage

```cpp
#include "controls/FluDatePickerViewMask.h"

auto* w = new FluDatePickerViewMask(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDatePickerViewMask(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void enterChanged(int nIndex, QEnterEvent* event)` |
| `void leaveChanged(int nIndex, QEvent* event)` |
| `void wheelChanged(int nIndex, QWheelEvent* event)` |

### Public Methods
| Method |
|---|
| `void addItem(QString text, int width, int height)` |
| `void setItemText(int index, QString text)` |
| `void paintBackground(QPainter& painter)` |
| `void paintText(QPainter& painter)` |

## Styling

`FluDatePickerViewMask` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
