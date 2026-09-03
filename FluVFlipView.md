# FluVFlipView

> **Languages:** English | [简体中文](FluVFlipView-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical flip view (`QScrollArea` based) paging through child widgets with up/down arrow buttons.

Inherits: `FluVFlipView` → `QScrollArea`.

## Usage

```cpp
#include "controls/FluVFlipView.h"

auto* w = new FluVFlipView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVFlipView(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addPixmap(QPixmap pixmap)` |
| `void hideOrShowTBButton(bool isEnter)` |

## Styling

`FluVFlipView` loads `FluVFlipView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVFlipView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
