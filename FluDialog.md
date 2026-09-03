# FluDialog

> **Languages:** English | [简体中文](FluDialog-zh-CN)

*Category: Overlay & Feedback · [Controls catalog](Guide-04-Controls)*

## Overview

A `QDialog` restyled with Fluent QSS (rounded corners, themed title/content/button areas).

Inherits: `FluDialog` → `QDialog`.

## Usage

```cpp
#include "controls/FluDialog.h"

auto* w = new FluDialog(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDialog(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `setFixedSize(width, height)` |

## Styling

`FluDialog` loads `FluDialog.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDialog.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluMessageBox](FluMessageBox)
- [FluInfoBar](FluInfoBar)
- [FluInfoBarMgr](FluInfoBarMgr)
- [FluTeachingTip](FluTeachingTip)
- [FluTeachingTipContent](FluTeachingTipContent)
