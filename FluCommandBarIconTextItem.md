# FluCommandBarIconTextItem

> **Languages:** English | [简体中文](FluCommandBarIconTextItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A command bar entry combining an icon and a text label.

Inherits: `FluCommandBarIconTextItem` → `FluCommandBarItem`.

## Usage

```cpp
#include "controls/FluCommandBarIconTextItem.h"

auto* w = new FluCommandBarIconTextItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCommandBarIconTextItem(QWidget* parent = nullptr)` | Constructor. |
| `FluCommandBarIconTextItem(FluAwesomeType type, QString text, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void showAtBottomLeft()` |
| `void showAtBottomRight()` |
| `void showAtBottomCenter()` |

## Styling

`FluCommandBarIconTextItem` loads `FluCommandBarIconTextItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCommandBarIconTextItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
