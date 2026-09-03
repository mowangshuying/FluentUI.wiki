# FluPMenuBarStyle

> **Languages:** English | [简体中文](FluPMenuBarStyle-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A `QProxyStyle` applying the property-paintable palette of `FluPMenuBar`.

Inherits: `FluPMenuBarStyle` → `QProxyStyle`.

## Usage

```cpp
#include "controls/FluPMenuBarStyle.h"

auto* w = new FluPMenuBarStyle(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluPMenuBarStyle(QStyle *parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `QColor getMenuBarItemNormalBackgroundColor() const` |
| `QColor getMenuBarItemSelectedBackgroundColor() const` |
| `QColor getMenuBarItemPressedBackgroundColor() const` |
| `QColor getMenuBarItemDisabledBackgroundColor() const` |
| `QColor getMenuBarItemForegroundColor() const` |
| `int getMenuBarItemMargin() const` |
| `int getMenuBarItemIconWH() const` |
| `int getMenuBarItemHeight() const` |
| `void setMenuBarItemNormalBackgroundColor(const QColor &color)` |
| `void setMenuBarItemSelectedBackgroundColor(const QColor &color)` |
| `void setMenuBarItemPressedBackgroundColor(const QColor &color)` |
| `void setMenuBarItemDisabledBackgroundColor(const QColor &color)` |
| `void setMenuBarItemForegroundColor(const QColor &color)` |
| `void setMenuBarItemMargin(int margin)` |
| `void setMenuBarItemIconWH(int iconWH)` |
| `void setMenuBarItemHeight(int height)` |
| `void drawMenuBarItem(const QStyleOption *option, QPainter *painter, const QWidget *widget = nullptr) const` |
| `void drawPrimitive(PrimitiveElement element, const QStyleOption *option, QPainter *painter, const QWidget *widget = nullptr) const override` |
| `void drawControl(ControlElement element, const QStyleOption *option, QPainter *painter, const QWidget *widget = nullptr) const override` |
| `QSize sizeFromContents(ContentsType type, const QStyleOption *option, const QSize &size, const QWidget *widget = nullptr) const override` |

## Styling

`FluPMenuBarStyle` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluRoundMenu](FluRoundMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
