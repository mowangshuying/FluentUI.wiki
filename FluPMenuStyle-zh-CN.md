# FluPMenuStyle

> **语言：** [English](FluPMenuStyle) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QProxyStyle` 实现，将 `FluPMenu` 的属性化配色应用到标准菜单度量与行为。

继承：`FluPMenuStyle` → `QProxyStyle`。

## 用法

```cpp
#include "controls/FluPMenuStyle.h"

auto* w = new FluPMenuStyle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPMenuStyle(QStyle* baseStyle = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void drawPrimitive(PrimitiveElement element, const QStyleOption* option, QPainter* painter, const QWidget* widget = nullptr) const override` |
| `void drawControl(ControlElement element, const QStyleOption* option, QPainter* painter, const QWidget* widget = nullptr) const override` |
| `int pixelMetric(PixelMetric metric, const QStyleOption* option = nullptr, const QWidget* widget = nullptr) const override` |
| `QSize sizeFromContents(ContentsType type, const QStyleOption* option, const QSize& size, const QWidget* widget) const override` |

## 样式

`FluPMenuStyle` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
