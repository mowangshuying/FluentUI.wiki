# FluColorViewHHandle

> **语言：** [English](FluColorViewHHandle) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

取色视图渐变区的水平拖动手柄。

继承：`FluColorViewHHandle` → `FluWidget`。

## 用法

```cpp
#include "controls/FluColorViewHHandle.h"

auto* w = new FluColorViewHHandle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluColorViewHHandle(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void colorChanged(QColor color)` |
| `void valueChanged(float percentage)` |
| `void pressed()` |

### 公有方法
| 方法 |
|---|
| `void setMaxValue(int value)` |
| `int getMaxValue()` |
| `void setMinValue(int value)` |
| `int getMinValue()` |
| `float getValue()` |
| `void setValue(float value)` |
| `void updateValueByMouseOperation(int xPosition, bool shouldEmitSignal = true)` |
| `void setFixedSize(int w, int h)` |
| `void setColor(QColor color, bool bEmitSignal = true)` |
| `QColor getColor()` |

## 样式

`FluColorViewHHandle` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
