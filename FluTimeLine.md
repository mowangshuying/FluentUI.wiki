# FluTimeLine

> **Languages:** English | [简体中文](FluTimeLine-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical timeline container (extends `FluVScrollView`) stacking `FluTimeLineItem` nodes connected by a guideline.

Inherits: `FluTimeLine` → `FluVScrollView`.

## Usage

```cpp
#include "controls/FluTimeLine.h"

auto* w = new FluTimeLine(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTimeLine(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addTimeLineItem(QString text)` |
| `void addTimeLineItem(int index, QString text)` |

## Styling

`FluTimeLine` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
