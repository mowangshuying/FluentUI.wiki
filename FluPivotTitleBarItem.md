# FluPivotTitleBarItem

> **Languages:** English | [简体中文](FluPivotTitleBarItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A single Pivot section header (text button) with selected-underline styling.

Inherits: `FluPivotTitleBarItem` → `QPushButton`.

## Usage

```cpp
#include "controls/FluPivotTitleBarItem.h"

auto* w = new FluPivotTitleBarItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPivotTitleBarItem(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setSelected(bool isSelected)` |
| `void setKey(QString key)` |
| `QString getKey()` |
| `void adjustItemSize()` |

## Styling

`FluPivotTitleBarItem` loads `FluPivotTitleBarItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPivotTitleBarItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
