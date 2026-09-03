# FluInfoBarMgr

> **Languages:** English | [简体中文](FluInfoBarMgr-zh-CN)

*Category: Overlay & Feedback · [Controls catalog](Guide-04-Controls)*

## Overview

Manager that queues and positions multiple `FluInfoBar` instances (stacking, auto-close timers) for a host widget.

Inherits: `FluInfoBarMgr` → `QObject`.

## Usage

```cpp
#include "controls/FluInfoBarMgr.h"

auto* w = new FluInfoBarMgr(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluInfoBarMgr(QObject* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `static void showInfoBar(QWidget* parentWidget, FluInfoBarSeverity severity, QString text, bool isCloseable = true, FluInfoBarPosition position = FluInfoBarPosition::TopCenter)` |
| `void addInfoBar(QWidget* parentWidget, FluInfoBar* infoBar, int disappearDuration = 800, FluInfoBarPosition position = FluInfoBarPosition::TopCenter)` |
| `void removeInfoBar(FluInfoBar* infoBar)` |

## Styling

`FluInfoBarMgr` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluDialog](FluDialog)
- [FluMessageBox](FluMessageBox)
- [FluInfoBar](FluInfoBar)
- [FluTeachingTip](FluTeachingTip)
- [FluTeachingTipContent](FluTeachingTipContent)
