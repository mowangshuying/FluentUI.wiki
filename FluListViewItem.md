# FluListViewItem

> **Languages:** English | [简体中文](FluListViewItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A list row used with `FluListView`, holding icon/text and optional right-side accessory widget.

Inherits: `FluListViewItem` → `QWidget`.

## Usage

```cpp
#include "controls/FluListViewItem.h"

auto* w = new FluListViewItem(this);
```

## API
No additional members beyond the base class.

## Styling

`FluListViewItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
- [FluTreeView](FluTreeView)
