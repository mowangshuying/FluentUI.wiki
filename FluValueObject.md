# FluValueObject

> **Languages:** English | [简体中文](FluValueObject-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A minimal `QObject` holding an animatable float `value` property, used as an animation proxy.

Inherits: `FluValueObject` → `QObject`.

## Usage

```cpp
#include "controls/FluValueObject.h"

auto* w = new FluValueObject(this);
```

## API
### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `value` | `float` | `getValue` | `setValue` | `` |

## Styling

`FluValueObject` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
