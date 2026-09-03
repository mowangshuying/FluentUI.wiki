# FluCommandBarSplitItem

> **Languages:** English | [简体中文](FluCommandBarSplitItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A split command bar entry: primary action plus a drop-down arrow opening a menu.

Inherits: `FluCommandBarSplitItem` → `FluCommandBarItem`.

## Usage

```cpp
#include "controls/FluCommandBarSplitItem.h"

auto* w = new FluCommandBarSplitItem(this);
```

## API
No additional members beyond the base class.

## Styling

`FluCommandBarSplitItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
