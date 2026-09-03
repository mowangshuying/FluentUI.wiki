# FluCompleterMenu

> **Languages:** English | [简体中文](FluCompleterMenu-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `FluRoundMenu` subclass presenting auto-completion candidates below a line edit.

Inherits: `FluCompleterMenu` → `FluRoundMenu`.

## Usage

```cpp
#include "controls/FluCompleterMenu.h"

auto* w = new FluCompleterMenu(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCompleterMenu(FluAutoSuggestBox* autoSuggestBox, QWidget* parent = nullptr)` | Constructor. |
| `FluCompleterMenu(QString title, FluAwesomeType iconType, QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void updateActions(std::vector<QString> strs)` |
| `void popup(QPoint pos)` |

## Styling

`FluCompleterMenu` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
