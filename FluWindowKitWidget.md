# FluWindowKitWidget

> **Languages:** English | [简体中文](FluWindowKitWidget-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

A window base built on qwindowkit (statically linked), an alternative to framelesshelper for native-feeling frameless windows.

Inherits: `FluWindowKitWidget` → `QWidget`.

## Usage

```cpp
#include "controls/FluWindowKitWidget.h"

auto* w = new FluWindowKitWidget(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluWindowKitWidget(QWidget *parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluWindowKitWidget` loads `FluWindowKitWidget.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluWindowKitWidget.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidget](FluFrameLessWidget)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx)
- [FluMSWindow](FluMSWindow)
- [FluWindowKitWindow](FluWindowKitWindow)
- [FluWindowKitTitleBar](FluWindowKitTitleBar)
