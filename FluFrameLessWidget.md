# FluFrameLessWidget

> **Languages:** English | [简体中文](FluFrameLessWidget-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

A frameless window base built on framelesshelper (statically linked): custom title bar, drag/resize, window shadow and snapping, with theme-aware chrome.

Inherits: `FluFrameLessWidget` → `framelesshelper::FramelessWidget`.

## Usage

```cpp
#include "controls/FluFrameLessWidget.h"

auto* w = new FluFrameLessWidget(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluFrameLessWidget(QWidget *parent = nullptr)` | Constructor. |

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

`FluFrameLessWidget` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx)
- [FluMSWindow](FluMSWindow)
- [FluWindowKitWidget](FluWindowKitWidget)
- [FluWindowKitWindow](FluWindowKitWindow)
- [FluWindowKitTitleBar](FluWindowKitTitleBar)
