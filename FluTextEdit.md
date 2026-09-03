# FluTextEdit

> **Languages:** English | [简体中文](FluTextEdit-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A multi-line text editor based on `QTextEdit` with Fluent focus/hover styling and themed scrollbars.

Inherits: `FluTextEdit` → `QTextEdit`.

## Usage

```cpp
#include "controls/FluTextEdit.h"

auto* w = new FluTextEdit(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTextEdit(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `bool getAutoAdjustSize()` |
| `void setAutoAdjustSize(bool isAdjustSize)` |

## Styling

`FluTextEdit` loads `FluTextEdit.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTextEdit.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEditWrap](FluTextEditWrap)
- [FluAutoSuggestBox](FluAutoSuggestBox)
