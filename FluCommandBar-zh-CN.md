# FluCommandBar

> **语言：** [English](FluCommandBar) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QFrame` 的 WinUI 命令栏，承载 `FluCommandBarItem` 条目（纯图标、图标+文本、拆分），支持溢出收纳。

继承：`FluCommandBar` → `QFrame`。

## 用法

```cpp
#include "controls/FluCommandBar.h"

auto* w = new FluCommandBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCommandBar(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setSpacing(int spacing)` |
| `int getSpacing()` |
| `void setHasMoreButton(bool hasMoreButton)` |
| `bool getHasMoreButton()` |
| `FluCommandBarIconItem* getMoreButton()` |
| `void insertBarItem(int index, FluCommandBarItem* barItem)` |
| `void addBarItem(FluCommandBarItem* barItem)` |
| `void removeBarItem(FluCommandBarItem* barItem)` |
| `void adjustBarItemPositon()` |

## 样式

`FluCommandBar` 在构造与主题切换时自动加载 `FluCommandBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCommandBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
