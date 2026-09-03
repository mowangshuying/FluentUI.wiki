# FluVFlipView

> **语言：** [English](FluVFlipView) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

垂直翻页视图（基于 `QScrollArea`），通过上/下箭头按钮在子控件间翻页。

继承：`FluVFlipView` → `QScrollArea`。

## 用法

```cpp
#include "controls/FluVFlipView.h"

auto* w = new FluVFlipView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVFlipView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void addPixmap(QPixmap pixmap)` |
| `void hideOrShowTBButton(bool isEnter)` |

## 样式

`FluVFlipView` 在构造与主题切换时自动加载 `FluVFlipView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVFlipView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
