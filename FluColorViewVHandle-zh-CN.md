# FluColorViewVHandle

> **语言：** [English](FluColorViewVHandle) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

取色视图色相条的垂直拖动手柄。

继承：`FluColorViewVHandle` → `FluWidget`。

## 用法

```cpp
#include "controls/FluColorViewVHandle.h"

auto* w = new FluColorViewVHandle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluColorViewVHandle(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setFixedSize(int w, int h)` |
| `void setColor(QColor color)` |
| `QColor getColor()` |

## 样式

`FluColorViewVHandle` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
