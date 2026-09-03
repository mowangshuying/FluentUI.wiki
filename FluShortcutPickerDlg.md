# FluShortcutPickerDlg

> **Languages:** English | [简体中文](FluShortcutPickerDlg-zh-CN)

*Category: Input · [Controls catalog](Guide-04-Controls)*

## Overview

The dialog wrapper of `FluShortcutPicker` for recording a new shortcut combination with conflict hints.

Inherits: `FluShortcutPickerDlg` → `FluMessageBox`.

## Usage

```cpp
#include "controls/FluShortcutPickerDlg.h"

auto* w = new FluShortcutPickerDlg(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluShortcutPickerDlg(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `std::vector<QString> getKeyTexts()` |
| `void setKeyTexts(std::vector<QString> keyTexts)` |
| `void updateKeys()` |
| `void clearLabels()` |
| `QString keyToString(int key, bool isShift = false)` |

## Styling

`FluShortcutPickerDlg` loads `FluShortcutPickerDlg.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluShortcutPickerDlg.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluLineEdit](FluLineEdit)
- [FluSearchLineEdit](FluSearchLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluTextEdit](FluTextEdit)
- [FluTextEditWrap](FluTextEditWrap)
