# FluAction

> **Languages:** English | [简体中文](FluAction-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `QAction` subclass carrying icon/text/shortcut plus a payload key, used to build menus uniformly.

Inherits: `FluAction` → `QAction`.

## Usage

```cpp
#include "controls/FluAction.h"

auto* w = new FluAction(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluAction(QObject* parent = nullptr)` | Constructor. |
| `FluAction(QString text, QObject* parent = nullptr)` | Constructor. |
| `FluAction(QIcon icon, QString text, QObject* parent = nullptr)` | Constructor. |
| `FluAction(FluAwesomeType type, QString text, QObject* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `FluAwesomeType getAwesomeType()` |
| `void setAwesomeType(FluAwesomeType type)` |
| `void setListWidgetItem(QListWidgetItem* item)` |
| `QListWidgetItem* getListWidgetItem()` |

## Styling

`FluAction` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
