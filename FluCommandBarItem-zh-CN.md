# FluCommandBarItem

> **语言：** [English](FluCommandBarItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

命令栏基础条目控件，带图标/文本/提示与按下/悬停状态。

继承：`FluCommandBarItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluCommandBarItem.h"

auto* w = new FluCommandBarItem(this);
```

## API
除基类外无新增成员。

## 样式

`FluCommandBarItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
