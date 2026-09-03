# FluTabBar

> **Languages:** English | [简体中文](FluTabBar-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The tab header strip of `FluTabView`, hosting `FluTabBarItem`s with a sliding selection indicator and add-tab button.

Inherits: `FluTabBar` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTabBar.h"

auto* w = new FluTabBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTabBar(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void addTabButtonClicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `std::vector<FluTabBarItem*> getTabBarItems()` |
| `QColor getSelectedTabColor() const` |
| `void addBarItem(FluTabBarItem* item)` |
| `void removeTabBarItem(FluTabBarItem* item)` |
| `void adjustAddTabButtonPosition()` |

## Styling

`FluTabBar` loads `FluTabBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTabBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
