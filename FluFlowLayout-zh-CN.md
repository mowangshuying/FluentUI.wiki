# FluFlowLayout

> **语言：** [English](FluFlowLayout) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

流式 `QLayout`，子控件自左向右排列，宽度不足时自动换行。

继承：`FluFlowLayout` → `QLayout`。

## 用法

```cpp
#include "controls/FluFlowLayout.h"

auto* w = new FluFlowLayout(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluFlowLayout(QWidget *parent, int margin = -1, int hSpacing = -1, int vSpacing = -1)` | 构造函数。 |
| `explicit FluFlowLayout(int margin = -1, int hSpacing = -1, int vSpacing = -1)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void addItem(QLayoutItem *item) override` |
| `void setSpacing(int hSpace, int vSpace)` |
| `int horizontalSpacing() const` |
| `int verticalSpacing() const` |
| `Qt::Orientations expandingDirections() const override` |
| `bool hasHeightForWidth() const override` |
| `int heightForWidth(int) const override` |
| `int count() const override` |
| `itemAt(int index) const override` |
| `QSize minimumSize() const override` |
| `void setGeometry(const QRect &rect) override` |
| `QSize sizeHint() const override` |
| `takeAt(int index) override` |
| `void removeAllWidgets()` |

## 样式

`FluFlowLayout` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
- [FluScrollArea](FluScrollArea-zh-CN)
