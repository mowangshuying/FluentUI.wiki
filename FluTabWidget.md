# FluTabWidget

> **Languages:** English | [简体中文](FluTabWidget-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A `QTabWidget` restyled with Fluent QSS (rounded tabs, themed pane border).

Inherits: `FluTabWidget` → `QTabWidget`.

## Usage

```cpp
#include "controls/FluTabWidget.h"

auto* w = new FluTabWidget(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTabWidget(QWidget *parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluTabWidget` loads `FluTabWidget.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTabWidget.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
