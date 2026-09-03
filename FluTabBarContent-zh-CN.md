# FluTabBarContent

> **语言：** [English](FluTabBarContent) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluTabView` 的内容区，堆叠与页签项关联的页面。

继承：`FluTabBarContent` → `QScrollArea`。

## 用法

```cpp
#include "controls/FluTabBarContent.h"

auto* w = new FluTabBarContent(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTabBarContent(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addBarItem(FluTabBarItem* item)` |
| `QColor getTabSelectedColor() const` |
| `void insertTabBarItem(int pos, FluTabBarItem* item)` |
| `void removeTabBarItem(FluTabBarItem* item)` |
| `int getSelectedTabBarItemIndex()` |
| `FluTabBarItem* getSelectedTabBarItem()` |
| `std::vector<FluTabBarItem*> getTabBarItems()` |
| `int getTabBarItemMaxWidth()` |
| `void setTabBarItemMaxWidth(int w)` |
| `int getTabBarItemMinWidth()` |
| `void setTabBarItemMinWidth(int w)` |

## 样式

`FluTabBarContent` 在构造与主题切换时自动加载 `FluTabBarContent.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTabBarContent.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
