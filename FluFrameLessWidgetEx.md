# FluFrameLessWidgetEx

> **Languages:** English | [简体中文](FluFrameLessWidgetEx-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

An extended frameless widget variant adding extra chrome/customization hooks on top of `FluFrameLessWidget`.

Inherits: `FluFrameLessWidgetEx` → `framelesshelper::FramelessWidget`.

## Usage

```cpp
#include "controls/FluFrameLessWidgetEx.h"

auto* w = new FluFrameLessWidgetEx(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluFrameLessWidgetEx(QWidget *parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void updateStyleSheet()` |

### Public Methods
| Method |
|---|
| `virtual void waitReady()` |
| `virtual void initialize()` |

## Styling

`FluFrameLessWidgetEx` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidget](FluFrameLessWidget)
- [FluMSWindow](FluMSWindow)
- [FluWindowKitWidget](FluWindowKitWidget)
- [FluWindowKitWindow](FluWindowKitWindow)
- [FluWindowKitTitleBar](FluWindowKitTitleBar)
