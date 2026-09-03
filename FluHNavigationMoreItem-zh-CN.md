# FluHNavigationMoreItem

> **语言：** [English](FluHNavigationMoreItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

水平导航栏的"更多"溢出条目，收纳无法容纳的条目。

继承：`FluHNavigationMoreItem` → `FluHNavigationItem`。

## 用法

```cpp
#include "controls/FluHNavigationMoreItem.h"

auto* w = new FluHNavigationMoreItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationMoreItem(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClicked()` |

### 公有槽
| 槽 |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void clearAllItemsSelectState()` |
| `void updateAllItemsStyleSheet()` |
| `void updateSelected(bool b)` |

## 样式

`FluHNavigationMoreItem` 在构造与主题切换时自动加载 `FluHNavigationMoreItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHNavigationMoreItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
