# FluTabBarContent

> **Languages:** English | [简体中文](FluTabBarContent-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The content area of `FluTabView` that stacks the pages associated with tab bar items.

Inherits: `FluTabBarContent` → `QScrollArea`.

## Usage

```cpp
#include "controls/FluTabBarContent.h"

auto* w = new FluTabBarContent(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTabBarContent(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addBarItem(FluTabBarItem* item)` |
| `QColor getTabSelectedColor() const` |
| `void insertTabBarItem(int pos, FluTabBarItem* item)` |
| `void removeTabBarItem(FluTabBarItem* item)` |
| `int getSelectedTabBarItemIndex()` |
| `FluTabBarItem* getSelectedTabBarItem()` |
| `std::vector<FluTabBarItem*> getTabBarItems()` |
| `int getTabBarItemMaxWidth()` |
| `void setTabBarItemMaxWidth(int w)` |
| `int getTabBarItemMinWidth()` |
| `void setTabBarItemMinWidth(int w)` |

## Styling

`FluTabBarContent` loads `FluTabBarContent.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTabBarContent.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
