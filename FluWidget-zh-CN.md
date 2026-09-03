# FluWidget

> **语言：** [English](FluWidget) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

组件库基础控件（`QWidget` 子类），提供主题变更接线与通用默认值，多数复合控件继承自它。

继承：`FluWidget` → `QWidget`。

## 用法

```cpp
#include "controls/FluWidget.h"

auto* w = new FluWidget(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluWidget(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `qssFileName()` |
| `setQssByFileName(qss, this, m_theme)` |

### 公有方法
| 方法 |
|---|
| `return QString()` |

## 样式

`FluWidget` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
