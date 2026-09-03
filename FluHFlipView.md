# FluHFlipView

> **Languages:** English | [简体中文](FluHFlipView-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A horizontal flip view (`QScrollArea` based) paging through child widgets with prev/next arrow buttons.

Inherits: `FluHFlipView` → `QScrollArea`.

## Usage

```cpp
#include "controls/FluHFlipView.h"

auto* w = new FluHFlipView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHFlipView(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addPixmap(QPixmap pixmap)` |
| `void hideOrShowRLButton(bool isEnter)` |

## Styling

`FluHFlipView` loads `FluHFlipView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHFlipView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
