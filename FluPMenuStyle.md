# FluPMenuStyle

> **Languages:** English | [简体中文](FluPMenuStyle-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `QProxyStyle` applying the property-paintable palette of `FluPMenu` to standard menu metrics/behavior.

Inherits: `FluPMenuStyle` → `QProxyStyle`.

## Usage

```cpp
#include "controls/FluPMenuStyle.h"

auto* w = new FluPMenuStyle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPMenuStyle(QStyle* baseStyle = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void drawPrimitive(PrimitiveElement element, const QStyleOption* option, QPainter* painter, const QWidget* widget = nullptr) const override` |
| `void drawControl(ControlElement element, const QStyleOption* option, QPainter* painter, const QWidget* widget = nullptr) const override` |
| `int pixelMetric(PixelMetric metric, const QStyleOption* option = nullptr, const QWidget* widget = nullptr) const override` |
| `QSize sizeFromContents(ContentsType type, const QStyleOption* option, const QSize& size, const QWidget* widget) const override` |

## Styling

`FluPMenuStyle` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
