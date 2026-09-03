# FluPaginationItem

> **Languages:** English | [简体中文](FluPaginationItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A single page-number button of `FluPagination`, with `pageNum` and `checked` properties.

Inherits: `FluPaginationItem` → `QPushButton`.

## Usage

```cpp
#include "controls/FluPaginationItem.h"

auto* w = new FluPaginationItem(this);
```

## API
### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `pageNum` | `int` | `getPageNum` | `setPageNum` | `` |
| `checked` | `bool` | `getChecked` | `setChecked` | `` |

### Public Methods
| Method |
|---|
| `setItemType(FluPaginationItemType::Num)` |
| `setChecked(false)` |
| `setFixedHeight(30)` |
| `setMinimumWidth(30)` |
| `onThemeChanged()` |
| `onThemeChanged()` |
| `setItemType(type)` |
| `polish(this)` |

## Styling

`FluPaginationItem` loads `FluPaginationItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluPaginationItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
