# FluHNavigationSearchItem

> **语言：** [English](FluHNavigationSearchItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

内嵌于水平导航栏的搜索框条目。

继承：`FluHNavigationSearchItem` → `FluHNavigationItem`。

## 用法

```cpp
#include "controls/FluHNavigationSearchItem.h"

auto* w = new FluHNavigationSearchItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationSearchItem(QWidget* parent = nullptr)` | 构造函数。 |

## 样式

`FluHNavigationSearchItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
