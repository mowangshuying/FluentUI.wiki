# FluScrollBarArrowButton

> **语言：** [English](FluScrollBarArrowButton) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluScrollBar` 两端的箭头步进按钮，带常规/悬停/边界颜色状态。

继承：`FluScrollBarArrowButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluScrollBarArrowButton.h"

auto* w = new FluScrollBarArrowButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScrollBarArrowButton(FluScrollBarArrowButtonType type = FluScrollBarArrowButtonType::ArrowUp, QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `normalColor` | `QColor` | `getNormalColor` | `setNormalColor` | `` |
| `hoverColor` | `QColor` | `getHoverColor` | `setHoverColor` | `` |
| `boundaryColor` | `QColor` | `getBoundaryColor` | `setBoundaryColor` | `` |

### 公有方法
| 方法 |
|---|
| `FluAwesomeType getIconTypeByArrowType(FluScrollBarArrowButtonType type)` |
| `void setAtBoundary(bool atBoundary)` |
| `bool isAtBoundary() const` |
| `QColor getNormalColor() const` |
| `void setNormalColor(QColor color)` |
| `QColor getHoverColor() const` |
| `void setHoverColor(QColor color)` |
| `QColor getBoundaryColor() const` |
| `void setBoundaryColor(QColor color)` |

## 样式

`FluScrollBarArrowButton` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
