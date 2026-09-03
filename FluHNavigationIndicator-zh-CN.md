# FluHNavigationIndicator

> **语言：** [English](FluHNavigationIndicator) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

水平导航栏的滑动选中指示器，`indicatorWidth` 属性控制宽度。

继承：`FluHNavigationIndicator` → `QWidget`。

## 用法

```cpp
#include "controls/FluHNavigationIndicator.h"

auto* w = new FluHNavigationIndicator(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationIndicator(QWidget *parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `indicatorWidth` | `int` | `indicatorWidth` | `setIndicatorWidth` | `` |

### 公有方法
| 方法 |
|---|
| `bool isSelected() const` |
| `void setSelected(bool b)` |
| `int indicatorWidth() const` |
| `void setIndicatorWidth(int w)` |
| `void animateSelect(bool selected)` |

## 样式

`FluHNavigationIndicator` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
