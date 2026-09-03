# FluTimeLineItem

> **语言：** [English](FluTimeLineItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

单个时间线节点：`FluTimeLineIcon` 标记 + 标题/描述文本。

继承：`FluTimeLineItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTimeLineItem.h"

auto* w = new FluTimeLineItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimeLineItem(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void addTextItem(QString text)` |
| `FluLabel* getLabelAt(int index)` |

## 样式

`FluTimeLineItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
