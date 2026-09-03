# FluShortcutPicker

> **Languages:** English | [简体中文](FluShortcutPicker-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

A keyboard-shortcut picker widget that captures key combinations (e.g. Ctrl+Shift+F) and shows them in Fluent style; used together with `FluShortcutPickerDlg`.

Inherits: `FluShortcutPicker` → `FluWidget`.

## Usage

```cpp
#include "controls/FluShortcutPicker.h"

auto* w = new FluShortcutPicker(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluShortcutPicker(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void updateKeys()` |
| `void clearLabels()` |

## Styling

`FluShortcutPicker` loads `FluShortcutPicker.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluShortcutPicker.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
