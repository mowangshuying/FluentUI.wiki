# FluListViewItem

> **语言：** [English](FluListViewItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

配合 `FluListView` 使用的列表行，承载图标/文本及可选的右侧附属控件。

继承：`FluListViewItem` → `QWidget`。

## 用法

```cpp
#include "controls/FluListViewItem.h"

auto* w = new FluListViewItem(this);
```

## API
除基类外无新增成员。

## 样式

`FluListViewItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
- [FluTreeView](FluTreeView-zh-CN)
