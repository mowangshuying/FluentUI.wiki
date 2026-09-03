# FluLoopView

> **Languages:** English | [简体中文](FluLoopView-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A `QListWidget`-based infinite looping column selector (used by date/time pickers); items wrap around when scrolling past either end.

Inherits: `FluLoopView` → `QListWidget`.

## Usage

```cpp
#include "controls/FluLoopView.h"

auto* w = new FluLoopView(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluLoopView(int fixedW = 80, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void visibaleMidIndexChanged(int index)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setAllItems(const std::vector<QString>& datas)` |
| `QString getCurrentText()` |
| `int getMaxVisibleNum()` |
| `void setMaxVisibleNum(int num)` |
| `int getVisibleMidIndex()` |
| `void setVisibaleMidIndex(int midIndex)` |
| `void scrollDown()` |
| `void scrollUp()` |
| `void scrollTo(int index)` |

## Styling

`FluLoopView` loads `FluLoopView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluLoopView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
