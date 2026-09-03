# FluTimeLine

> **语言：** [English](FluTimeLine) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

垂直时间线容器（继承 `FluVScrollView`），堆叠由引导线串联的 `FluTimeLineItem` 节点。

继承：`FluTimeLine` → `FluVScrollView`。

## 用法

```cpp
#include "controls/FluTimeLine.h"

auto* w = new FluTimeLine(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimeLine(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void addTimeLineItem(QString text)` |
| `void addTimeLineItem(int index, QString text)` |

## 样式

`FluTimeLine` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
