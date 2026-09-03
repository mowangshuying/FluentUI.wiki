# FluScrollDelegate

> **语言：** [English](FluScrollDelegate) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

辅助 `QObject`，将滚动手势/滚轮行为接入滚动区域内容，实现平滑滚动。

继承：`FluScrollDelegate` → `QObject`。

## 用法

```cpp
#include "controls/FluScrollDelegate.h"

auto* w = new FluScrollDelegate(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScrollDelegate(QAbstractScrollArea* scrollArea = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `FluScrollBar* getVerticalScrollBar()` |
| `FluScrollBar* getHorizontalScrollBar()` |

## 样式

`FluScrollDelegate` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
