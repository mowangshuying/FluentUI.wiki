# FluSearchLineEdit

> **Languages:** English | [简体中文](FluSearchLineEdit-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A search box combining `FluLineEdit` with a search icon and an embedded clear button; emits search requests on Enter.

Inherits: `FluSearchLineEdit` → `FluWidget`.

## Usage

```cpp
#include "controls/FluSearchLineEdit.h"

auto* w = new FluSearchLineEdit(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSearchLineEdit(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void onSearchButtonClicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QString getText()` |
| `void setText(QString text)` |
| `void setPlaceholderText(QString text)` |
| `QString getPlaceholderText()` |
| `void setEnabled(bool enabled)` |

## Styling

`FluSearchLineEdit` loads `FluSearchLineEdit.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSearchLineEdit.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
- [FluAutoSuggestBox](FluAutoSuggestBox)
