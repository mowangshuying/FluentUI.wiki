# FluPivotTitleBar

> **Languages:** English | [简体中文](FluPivotTitleBar-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The title strip of `FluPivot` hosting `FluPivotTitleBarItem` section headers.

Inherits: `FluPivotTitleBar` → `FluWidget`.

## Usage

```cpp
#include "controls/FluPivotTitleBar.h"

auto* w = new FluPivotTitleBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPivotTitleBar(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addTitleBarItem(FluPivotTitleBarItem* item)` |
| `void setCurTitleBarItem(FluPivotTitleBarItem* titleBarItem)` |

## Styling

`FluPivotTitleBar` loads `FluPivotTitleBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPivotTitleBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
