# FluStackedLayout

> **语言：** [English](FluStackedLayout) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QStackedLayout` 子类，为导航外壳提供带动画的页面切换。

继承：`FluStackedLayout` → `QStackedLayout`。

## 用法

```cpp
#include "controls/FluStackedLayout.h"

auto* w = new FluStackedLayout(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluStackedLayout()` | 构造函数。 |
| `FluStackedLayout(QWidget *parent)` | 构造函数。 |
| `FluStackedLayout(QLayout *parentLayout)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void addWidget(QString str, QWidget *w)` |
| `int addWidget(QWidget *w)` |
| `void removeWidget(QString str, QWidget *w)` |
| `void setCurrentWidget(QString str)` |
| `getWidget(QString str)` |

## 样式

`FluStackedLayout` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
