# FluColorViewGradient

> **语言：** [English](FluColorViewGradient) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluColorView` 内的饱和度/明度渐变区，带可拖拽选择手柄。

继承：`FluColorViewGradient` → `FluWidget`。

## 用法

```cpp
#include "controls/FluColorViewGradient.h"

auto* w = new FluColorViewGradient(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluColorViewGradient(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void colorChanged(QColor color)` |

### 公有方法
| 方法 |
|---|
| `void setFixedSize(int w, int h)` |
| `void setColor(QColor color)` |
| `QColor getColor()` |
| `bool findColor(QColor color, QPoint& point)` |
| `bool isCloseTo(int target, int current, int radius)` |
| `void circleMoveToPoint(QColor color)` |

## 样式

`FluColorViewGradient` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
