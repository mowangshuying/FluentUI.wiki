# FluBusyProgressRing

> **Languages:** English | [简体中文](FluBusyProgressRing-zh-CN)

*Category: Overlay & Feedback · [Controls catalog](Guide-04-Controls)*

## Overview

An indeterminate busy ring animated continuously; `circleColor` property sets the ring color.

Inherits: `FluBusyProgressRing` → `FluWidget`.

## Usage

```cpp
#include "controls/FluBusyProgressRing.h"

auto* w = new FluBusyProgressRing(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluBusyProgressRing(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `circleColor` | `QColor` | `getCircleColor` | `setCircleColor` | `` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QColor getCircleColor()` |
| `void setCircleColor(QColor color)` |
| `QPointF getPoint(int angle)` |
| `int getSpeed(int angle)` |

## Styling

`FluBusyProgressRing` loads `FluBusyProgressRing.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluBusyProgressRing.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluDialog](FluDialog)
- [FluMessageBox](FluMessageBox)
- [FluInfoBar](FluInfoBar)
- [FluInfoBarMgr](FluInfoBarMgr)
- [FluTeachingTip](FluTeachingTip)
