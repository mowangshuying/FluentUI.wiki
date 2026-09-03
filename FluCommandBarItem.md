# FluCommandBarItem

> **Languages:** English | [简体中文](FluCommandBarItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

Base command bar entry widget with icon/text/tooltip and pressed/hover states.

Inherits: `FluCommandBarItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluCommandBarItem.h"

auto* w = new FluCommandBarItem(this);
```

## API
No additional members beyond the base class.

## Styling

`FluCommandBarItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
