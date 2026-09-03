# FluPMenuBarStyle

> **语言：** [English](FluPMenuBarStyle) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QProxyStyle` 实现，应用 `FluPMenuBar` 的属性化配色。

继承：`FluPMenuBarStyle` → `QProxyStyle`。

## 用法

```cpp
#include "controls/FluPMenuBarStyle.h"

auto* w = new FluPMenuBarStyle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPMenuBarStyle(QStyle *parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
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

## 样式

`FluPMenuBarStyle` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
