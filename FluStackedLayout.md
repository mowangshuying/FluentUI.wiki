# FluStackedLayout

> **Languages:** English | [简体中文](FluStackedLayout-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A `QStackedLayout` subclass adding animated page switching used by navigation shells.

Inherits: `FluStackedLayout` → `QStackedLayout`.

## Usage

```cpp
#include "controls/FluStackedLayout.h"

auto* w = new FluStackedLayout(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluStackedLayout()` | Constructor. |
| `FluStackedLayout(QWidget *parent)` | Constructor. |
| `FluStackedLayout(QLayout *parentLayout)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addWidget(QString str, QWidget *w)` |
| `int addWidget(QWidget *w)` |
| `void removeWidget(QString str, QWidget *w)` |
| `void setCurrentWidget(QString str)` |
| `getWidget(QString str)` |

## Styling

`FluStackedLayout` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
