# FluTeachingTip

> **Languages:** English | [简体中文](FluTeachingTip-zh-CN)

*Category: Overlay & Feedback · [Controls catalog](Guide-04-Controls)*

## Overview

A teaching-tip popup pointing at a target widget with title/description and optional action button, auto-dismissing after a duration.

Inherits: `FluTeachingTip` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTeachingTip.h"

auto* w = new FluTeachingTip(this);
```

## API
No additional members beyond the base class.

## Styling

`FluTeachingTip` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluDialog](FluDialog)
- [FluMessageBox](FluMessageBox)
- [FluInfoBar](FluInfoBar)
- [FluInfoBarMgr](FluInfoBarMgr)
- [FluTeachingTipContent](FluTeachingTipContent)
