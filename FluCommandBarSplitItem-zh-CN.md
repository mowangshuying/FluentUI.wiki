# FluCommandBarSplitItem

> **语言：** [English](FluCommandBarSplitItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

拆分式命令栏条目：主动作 + 下拉箭头，箭头打开菜单。

继承：`FluCommandBarSplitItem` → `FluCommandBarItem`。

## 用法

```cpp
#include "controls/FluCommandBarSplitItem.h"

auto* w = new FluCommandBarSplitItem(this);
```

## API
除基类外无新增成员。

## 样式

`FluCommandBarSplitItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
