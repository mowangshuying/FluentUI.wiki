# FluTriangle

> **语言：** [English](FluTriangle) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

自绘三角形控件（方向由 `FluTriangleOrient` 枚举指定：上/下/左/右），用于提示/浮层箭头。

继承：`FluTriangle` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTriangle.h"

auto* w = new FluTriangle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTriangle(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `QList<QPoint> getPointsByOrient(FluTriangleOrient orient)` |

## 样式

`FluTriangle` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
