# FluTeachingTipContent

> **Languages:** English | [简体中文](FluTeachingTipContent-zh-CN)

*Category: Overlay & Feedback · [Controls catalog](Guide-04-Controls)*

## Overview

The content panel of `FluTeachingTip` holding title, description, image and buttons.

Inherits: `FluTeachingTipContent` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTeachingTipContent.h"

auto* w = new FluTeachingTipContent(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTeachingTipContent(QWidget* parent = nullptr)` | Constructor. |

## Styling

`FluTeachingTipContent` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluDialog](FluDialog)
- [FluMessageBox](FluMessageBox)
- [FluInfoBar](FluInfoBar)
- [FluInfoBarMgr](FluInfoBarMgr)
- [FluTeachingTip](FluTeachingTip)
