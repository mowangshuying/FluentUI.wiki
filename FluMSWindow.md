# FluMSWindow

> **Languages:** English | [简体中文](FluMSWindow-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

A Microsoft-Store-style full window combining `FluFrameLessWidget` chrome with a `FluMSNavigationView` shell; `addWidget()` registers navigation pages.

Inherits: `FluMSWindow` → `FluFrameLessWidget`.

## Usage

```cpp
#include "controls/FluMSWindow.h"

auto* w = new FluMSWindow(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMSWindow(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addWidget(FluAwesomeType awesomeType, QString text, QString key, QWidget* page, FluMSNavigationItemPosition position)` |

## Styling

`FluMSWindow` loads `FluMSWindow.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluMSWindow.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidget](FluFrameLessWidget)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx)
- [FluWindowKitWidget](FluWindowKitWidget)
- [FluWindowKitWindow](FluWindowKitWindow)
- [FluWindowKitTitleBar](FluWindowKitTitleBar)
