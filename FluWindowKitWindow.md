# FluWindowKitWindow

> **Languages:** English | [简体中文](FluWindowKitWindow-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

A `QMainWindow`-based qwindowkit window with Fluent styling for standard app windows.

Inherits: `FluWindowKitWindow` → `QMainWindow`.

## Usage

```cpp
#include "controls/FluWindowKitWindow.h"

auto* w = new FluWindowKitWindow(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluWindowKitWindow(QWidget *parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluWindowKitWindow` loads `FluWindowKitWindow.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluWindowKitWindow.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidget](FluFrameLessWidget)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx)
- [FluMSWindow](FluMSWindow)
- [FluWindowKitWidget](FluWindowKitWidget)
- [FluWindowKitTitleBar](FluWindowKitTitleBar)
