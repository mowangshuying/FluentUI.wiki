# FluRoundMenuView

> **Languages:** English | [简体中文](FluRoundMenuView-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `QListWidget`-based list used inside round menus to render selectable rows; `btSpacing` toggles spacing between items.

Inherits: `FluRoundMenuView` → `QListWidget`.

## Usage

```cpp
#include "controls/FluRoundMenuView.h"

auto* w = new FluRoundMenuView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluRoundMenuView(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `btSpacing` | `bool` | `getBTSpacing` | `setBTSpacing` | `` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void insertItem(int row, QListWidgetItem* item)` |
| `void addItem(QListWidgetItem* item)` |
| `QListWidgetItem* takeItem(int row)` |
| `void setItemHeight(int height)` |
| `void setMaxVisibleItems(int num)` |
| `int getMaxVisibleItems()` |
| `int heightForAnimation(QPoint pos, FluMenuAniType aniType)` |
| `int itemsHeight()` |
| `bool getBTSpacing()` |
| `void setBTSpacing(bool isBTSpacing)` |
| `void hockEvent(QEvent* event)` |

## Styling

`FluRoundMenuView` loads `FluRoundMenuView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluRoundMenuView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluToolTip](FluToolTip)
