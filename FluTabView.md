# FluTabView

> **Languages:** English | [简体中文](FluTabView-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A WinUI-style tab view container: manages `FluTabBarItem` headers on a `FluTabBar` plus the page content area, supporting add/close tab actions.

Inherits: `FluTabView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTabView.h"

auto* w = new FluTabView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTabView(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void addTabButtonClicked()` |

### Public Methods
| Method |
|---|
| `void addTab(QString tabString, QWidget* tabWidget)` |
| `void updateJunctionOverlay()` |

## Styling

`FluTabView` loads `FluTabView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTabView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
