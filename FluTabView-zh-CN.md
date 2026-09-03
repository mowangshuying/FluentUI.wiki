# FluTabView

> **语言：** [English](FluTabView) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

WinUI 风格标签页容器：在 `FluTabBar` 上管理 `FluTabBarItem` 页签头并承载页面内容区，支持新建/关闭页签。

继承：`FluTabView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTabView.h"

auto* w = new FluTabView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTabView(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void addTabButtonClicked()` |

### 公有方法
| 方法 |
|---|
| `void addTab(QString tabString, QWidget* tabWidget)` |
| `void updateJunctionOverlay()` |

## 样式

`FluTabView` 在构造与主题切换时自动加载 `FluTabView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTabView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
