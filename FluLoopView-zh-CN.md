# FluLoopView

> **语言：** [English](FluLoopView) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QListWidget` 的无限循环列选择器（供日期/时间选择器使用），滚动越过两端时自动回绕。

继承：`FluLoopView` → `QListWidget`。

## 用法

```cpp
#include "controls/FluLoopView.h"

auto* w = new FluLoopView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluLoopView(int fixedW = 80, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void visibaleMidIndexChanged(int index)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setAllItems(const std::vector<QString>& datas)` |
| `QString getCurrentText()` |
| `int getMaxVisibleNum()` |
| `void setMaxVisibleNum(int num)` |
| `int getVisibleMidIndex()` |
| `void setVisibaleMidIndex(int midIndex)` |
| `void scrollDown()` |
| `void scrollUp()` |
| `void scrollTo(int index)` |

## 样式

`FluLoopView` 在构造与主题切换时自动加载 `FluLoopView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluLoopView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
