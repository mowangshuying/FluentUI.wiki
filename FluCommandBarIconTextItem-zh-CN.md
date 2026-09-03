# FluCommandBarIconTextItem

> **语言：** [English](FluCommandBarIconTextItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

图标 + 文本组合的命令栏条目。

继承：`FluCommandBarIconTextItem` → `FluCommandBarItem`。

## 用法

```cpp
#include "controls/FluCommandBarIconTextItem.h"

auto* w = new FluCommandBarIconTextItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCommandBarIconTextItem(QWidget* parent = nullptr)` | 构造函数。 |
| `FluCommandBarIconTextItem(FluAwesomeType type, QString text, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void showAtBottomLeft()` |
| `void showAtBottomRight()` |
| `void showAtBottomCenter()` |

## 样式

`FluCommandBarIconTextItem` 在构造与主题切换时自动加载 `FluCommandBarIconTextItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCommandBarIconTextItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
