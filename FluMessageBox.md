# FluMessageBox

> **Languages:** English | [简体中文](FluMessageBox-zh-CN)

*Category: Overlay & Feedback · [Controls catalog](Guide-04-Controls)*

## Overview

A message box dialog (icon + title + text + buttons) built on `QDialog` with Fluent styling.

Inherits: `FluMessageBox` → `QDialog`.

## Usage

```cpp
#include "controls/FluMessageBox.h"

auto* w = new FluMessageBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMessageBox(QString title, QString info, QWidget* parent)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |
| `void onTitleChanged(QString title)` |
| `void onInfoChanged(QString info)` |

### Public Methods
| Method |
|---|
| `QString getTitle()` |
| `void setTitle(QString title)` |
| `QString getInfo()` |
| `void setInfo(QString info)` |

## Styling

`FluMessageBox` loads `FluMessageBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluMessageBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluDialog](FluDialog)
- [FluInfoBar](FluInfoBar)
- [FluInfoBarMgr](FluInfoBarMgr)
- [FluTeachingTip](FluTeachingTip)
- [FluTeachingTipContent](FluTeachingTipContent)
