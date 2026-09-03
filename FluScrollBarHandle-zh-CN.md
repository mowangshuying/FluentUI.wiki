# FluScrollBarHandle

> **语言：** [English](FluScrollBarHandle) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluScrollBar` 的可拖拽滑块，`thickness` 与悬停色为属性。

继承：`FluScrollBarHandle` → `QWidget`。

## 用法

```cpp
#include "controls/FluScrollBarHandle.h"

auto* w = new FluScrollBarHandle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScrollBarHandle(Qt::Orientation orientation, QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `thickness` | `int` | `getThickness` | `setThickness` | `` |
| `handleHoverColor` | `QColor` | `getHandleHoverColor` | `setHandleHoverColor` | `` |

### 公有方法
| 方法 |
|---|
| `update()` |
| `QColor getHandleHoverColor() const` |
| `void setHandleHoverColor(QColor color)` |
| `int getThickness() const` |
| `void setThickness(int t)` |
| `void setHovered(bool hovered)` |
| `bool isHovered() const` |

## 样式

`FluScrollBarHandle` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
