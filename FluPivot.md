# FluPivot

> **Languages:** English | [简体中文](FluPivot-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A WinUI Pivot-style page container: a `FluPivotTitleBar` of section titles over a stacked content area, switching sections with a sliding underline.

Inherits: `FluPivot` → `FluWidget`.

## Usage

```cpp
#include "controls/FluPivot.h"

auto* w = new FluPivot(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPivot(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void pivotItemChanged(FluPivotTitleBarItem* item)` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addPivotItem(QString key, QWidget* widget)` |
| `void addPivotItem(FluPivotTitleBarItem* item, QWidget* widget)` |

## Styling

`FluPivot` loads `FluPivot.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPivot.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
