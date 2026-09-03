# FluVNavigationMenuItem

> **语言：** [English](FluVNavigationMenuItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

垂直导航栏的菜单式分组条目，可展开子条目。

继承：`FluVNavigationMenuItem` → `FluVNavigationItem`。

## 用法

```cpp
#include "controls/FluVNavigationMenuItem.h"

auto* w = new FluVNavigationMenuItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVNavigationMenuItem(QWidget *parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void menuItemClicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setItemWidth(int width)` |
| `void setItemHeight(int height)` |

## 样式

`FluVNavigationMenuItem` 在构造与主题切换时自动加载 `FluVNavigationMenuItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVNavigationMenuItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
