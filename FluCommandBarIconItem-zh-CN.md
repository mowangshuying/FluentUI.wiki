# FluCommandBarIconItem

> **语言：** [English](FluCommandBarIconItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

纯图标命令栏条目。

继承：`FluCommandBarIconItem` → `FluCommandBarItem`。

## 用法

```cpp
#include "controls/FluCommandBarIconItem.h"

auto* w = new FluCommandBarIconItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCommandBarIconItem(QWidget* parent = nullptr)` | 构造函数。 |
| `FluCommandBarIconItem(FluAwesomeType type, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有方法
| 方法 |
|---|
| `FluRoundMenu* getRoundMenu()` |
| `void setRoundMenu(FluRoundMenu* menu)` |
| `void showAtBottomLeft()` |
| `void showAtBottomRight()` |
| `void showAtBottomCenter()` |

## 样式

`FluCommandBarIconItem` 在构造与主题切换时自动加载 `FluCommandBarIconItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCommandBarIconItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
