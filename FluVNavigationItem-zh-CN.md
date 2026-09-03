# FluVNavigationItem

> **语言：** [English](FluVNavigationItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

垂直导航栏条目基类，定义选中/悬停等共享状态与点击行为。

继承：`FluVNavigationItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluVNavigationItem.h"

auto* w = new FluVNavigationItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVNavigationItem(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setState(FluVNavigationState state)` |
| `FluVNavigationState getState()` |
| `void setParentView(FluVNavigationView* view)` |
| `FluVNavigationView* getParentView()` |
| `FluVNavigationFlyIconTextItem* getFlyItem()` |
| `void setParentFlyItem(FluVNavigationFlyIconTextItem* flyItem)` |
| `FluVNavigationItemType getItemType()` |
| `void setItemType(FluVNavigationItemType itemType)` |
| `virtual int getItemHeight()` |
| `virtual void setLong(bool isLong)` |
| `setFixedWidth(width)` |
| `setFixedHeight(height)` |
| `bool isLong()` |
| `QString getKey()` |
| `void setKey(QString key)` |

## 样式

`FluVNavigationItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
