# FluScrollArea

> **语言：** [English](FluScrollArea) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QScrollArea` 基类，应用 Fluent 滚动条样式与视口设置，供滚动视图家族共享。

继承：`FluScrollArea` → `QScrollArea`。

## 用法

```cpp
#include "controls/FluScrollArea.h"

auto* w = new FluScrollArea(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScrollArea(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void hideVScrollBar()` |
| `void hideHScrollBar()` |

## 样式

`FluScrollArea` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
