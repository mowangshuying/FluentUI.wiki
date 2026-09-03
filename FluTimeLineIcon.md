# FluTimeLineIcon

> **Languages:** English | [简体中文](FluTimeLineIcon-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

The circular icon marker rendered at the left of each `FluTimeLineItem`.

Inherits: `FluTimeLineIcon` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTimeLineIcon.h"

auto* w = new FluTimeLineIcon(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimeLineIcon(QWidget* parent = nullptr)` | Constructor. |

## Styling

`FluTimeLineIcon` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
