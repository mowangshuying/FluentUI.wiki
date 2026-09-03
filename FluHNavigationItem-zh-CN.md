# FluHNavigationItem

> **语言：** [English](FluHNavigationItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

水平导航栏条目基类，定义选中/悬停等共享状态与按键处理。

继承：`FluHNavigationItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluHNavigationItem.h"

auto* w = new FluHNavigationItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationItem(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setParentView(FluHNavigationView* view)` |
| `FluHNavigationView* getParentView()` |
| `FluHNavigationItemType getItemType()` |
| `void setItemType(FluHNavigationItemType itemType)` |

## 样式

`FluHNavigationItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
