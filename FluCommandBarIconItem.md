# FluCommandBarIconItem

> **Languages:** English | [简体中文](FluCommandBarIconItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

An icon-only command bar entry.

Inherits: `FluCommandBarIconItem` → `FluCommandBarItem`.

## Usage

```cpp
#include "controls/FluCommandBarIconItem.h"

auto* w = new FluCommandBarIconItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCommandBarIconItem(QWidget* parent = nullptr)` | Constructor. |
| `FluCommandBarIconItem(FluAwesomeType type, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Methods
| Method |
|---|
| `FluRoundMenu* getRoundMenu()` |
| `void setRoundMenu(FluRoundMenu* menu)` |
| `void showAtBottomLeft()` |
| `void showAtBottomRight()` |
| `void showAtBottomCenter()` |

## Styling

`FluCommandBarIconItem` loads `FluCommandBarIconItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCommandBarIconItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
