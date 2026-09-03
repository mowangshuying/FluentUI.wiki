# FluTimeLineIcon

> **语言：** [English](FluTimeLineIcon) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

绘制在每个 `FluTimeLineItem` 左侧的圆形图标标记。

继承：`FluTimeLineIcon` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTimeLineIcon.h"

auto* w = new FluTimeLineIcon(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimeLineIcon(QWidget* parent = nullptr)` | 构造函数。 |

## 样式

`FluTimeLineIcon` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
