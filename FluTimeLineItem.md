# FluTimeLineItem

> **Languages:** English | [简体中文](FluTimeLineItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A single timeline node: `FluTimeLineIcon` marker plus title/description text.

Inherits: `FluTimeLineItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTimeLineItem.h"

auto* w = new FluTimeLineItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimeLineItem(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addTextItem(QString text)` |
| `FluLabel* getLabelAt(int index)` |

## Styling

`FluTimeLineItem` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
