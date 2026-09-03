# FluTimePickerViewMask

> **Languages:** English | [简体中文](FluTimePickerViewMask-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The dismiss-on-outside-click mask layer used by the time picker popup views.

Inherits: `FluTimePickerViewMask` → `QWidget`.

## Usage

```cpp
#include "controls/FluTimePickerViewMask.h"

auto* w = new FluTimePickerViewMask(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimePickerViewMask(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void enterChanged(int index, QEnterEvent* event)` |
| `void leaveChanged(int index, QEvent* event)` |
| `void wheelChanged(int index, QWheelEvent* event)` |

### Public Methods
| Method |
|---|
| `void addItem(QString text, int w, int h)` |
| `void setItemText(int index, QString text)` |
| `void paintBackground(QPainter& painter)` |
| `void paintText(QPainter& painter)` |

## Styling

`FluTimePickerViewMask` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
