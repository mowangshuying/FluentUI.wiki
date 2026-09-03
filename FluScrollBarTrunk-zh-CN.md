# FluScrollBarTrunk

> **语言：** [English](FluScrollBarTrunk) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluScrollBar` 的轨道（背景槽）部分。

继承：`FluScrollBarTrunk` → `QWidget`。

## 用法

```cpp
#include "controls/FluScrollBarTrunk.h"

auto* w = new FluScrollBarTrunk(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScrollBarTrunk(Qt::Orientation orientation = Qt::Orientation::Vertical, QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void init(Qt::Orientation orientation)` |
| `void initVertical(Qt::Orientation orientation)` |
| `void initHorizontal(Qt::Orientation orientation)` |
| `void initOpacityAnimation()` |
| `FluScrollBarArrowButton* getPreButton()` |
| `FluScrollBarArrowButton* getLstButton()` |
| `void setTrunkBackgroundColor(QColor color)` |
| `QColor getTrunkBackgroundColor()` |
| `void expandTrunk()` |
| `void collapseTrunk()` |
| `void drawTrunkBackground(QPainter* painter)` |

## 样式

`FluScrollBarTrunk` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
