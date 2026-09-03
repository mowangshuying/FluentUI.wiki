# FluCommandBar

> **Languages:** English | [简体中文](FluCommandBar-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A `QFrame`-based WinUI command bar hosting `FluCommandBarItem` entries (icon, icon+text, split) with overflow handling.

Inherits: `FluCommandBar` → `QFrame`.

## Usage

```cpp
#include "controls/FluCommandBar.h"

auto* w = new FluCommandBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCommandBar(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setSpacing(int spacing)` |
| `int getSpacing()` |
| `void setHasMoreButton(bool hasMoreButton)` |
| `bool getHasMoreButton()` |
| `FluCommandBarIconItem* getMoreButton()` |
| `void insertBarItem(int index, FluCommandBarItem* barItem)` |
| `void addBarItem(FluCommandBarItem* barItem)` |
| `void removeBarItem(FluCommandBarItem* barItem)` |
| `void adjustBarItemPositon()` |

## Styling

`FluCommandBar` loads `FluCommandBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCommandBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
