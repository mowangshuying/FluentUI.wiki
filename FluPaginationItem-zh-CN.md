# FluPaginationItem

> **语言：** [English](FluPaginationItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluPagination` 的单个页码按钮，带 `pageNum` 与 `checked` 属性。

继承：`FluPaginationItem` → `QPushButton`。

## 用法

```cpp
#include "controls/FluPaginationItem.h"

auto* w = new FluPaginationItem(this);
```

## API
### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `pageNum` | `int` | `getPageNum` | `setPageNum` | `` |
| `checked` | `bool` | `getChecked` | `setChecked` | `` |

### 公有方法
| 方法 |
|---|
| `setItemType(FluPaginationItemType::Num)` |
| `setChecked(false)` |
| `setFixedHeight(30)` |
| `setMinimumWidth(30)` |
| `onThemeChanged()` |
| `onThemeChanged()` |
| `setItemType(type)` |
| `polish(this)` |

## 样式

`FluPaginationItem` 在构造与主题切换时自动加载 `FluPaginationItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPaginationItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
