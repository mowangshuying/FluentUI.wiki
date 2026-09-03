# FluTabBar

> **语言：** [English](FluTabBar) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluTabView` 的页签头条带，承载 `FluTabBarItem`，带滑动选中指示器与新建页签按钮。

继承：`FluTabBar` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTabBar.h"

auto* w = new FluTabBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTabBar(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void addTabButtonClicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `std::vector<FluTabBarItem*> getTabBarItems()` |
| `QColor getSelectedTabColor() const` |
| `void addBarItem(FluTabBarItem* item)` |
| `void removeTabBarItem(FluTabBarItem* item)` |
| `void adjustAddTabButtonPosition()` |

## 样式

`FluTabBar` 在构造与主题切换时自动加载 `FluTabBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTabBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
