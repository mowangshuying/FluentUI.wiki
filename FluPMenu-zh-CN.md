# FluPMenu

> **语言：** [English](FluPMenu) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

属性化绘制的菜单：背景、边框、条目常规/选中/按下/禁用颜色均以 Q_PROPERTY 暴露。

继承：`FluPMenu` → `QMenu`。

## 用法

```cpp
#include "controls/FluPMenu.h"

auto* w = new FluPMenu(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPMenu(QWidget *parent = nullptr)` | 构造函数。 |
| `FluPMenu(const QString &title, QWidget *parent = nullptr)` | 构造函数。 |
| `new FluPMenu(title, this)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `ppMenuBackgroundColor` | `QColor` | `getMenuBackgroundColor` | `setMenuBackgroundColor` | `` |
| `ppMenuBorderColor` | `QColor` | `getMenuBorderColor` | `setMenuBorderColor` | `` |
| `ppMenuItemNormalBackgroundColor` | `QColor` | `getMenuItemNormalBackgroundColor` | `setMenuItemNormalBackgroundColor` | `` |
| `ppMenuItemSelectedBackgroundColor` | `QColor` | `getMenuItemSelectedBackgroundColor` | `setMenuItemSelectedBackgroundColor` | `` |
| `ppMenuItemDisabledBackgroundColor` | `QColor` | `getMenuItemDisabledBackgroundColor` | `setMenuItemDisabledBackgroundColor` | `` |
| `ppMenuItemForegroundColor` | `QColor` | `getMenuItemForegroundColor` | `setMenuItemForegroundColor` | `` |
| `ppMenuItemDisabledForegroundColor` | `QColor` | `getMenuItemDisabledForegroundColor` | `setMenuItemDisabledForegroundColor` | `` |
| `ppMenuItemSpacing` | `int` | `getMenuItemSpacing` | `setMenuItemSpacing` | `` |
| `ppMenuItemIconWH` | `int` | `getMenuItemIconWH` | `setMenuItemIconWH` | `` |
| `ppMenuItemHeight` | `int` | `getMenuItemHeight` | `setMenuItemHeight` | `` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `getMenuBackgroundColor()` |
| `setMenuBackgroundColor(color)` |
| `getMenuBorderColor()` |
| `setMenuBorderColor(color)` |
| `getMenuItemNormalBackgroundColor()` |
| `setMenuItemNormalBackgroundColor(color)` |
| `getMenuItemSelectedBackgroundColor()` |
| `setMenuItemSelectedBackgroundColor(color)` |
| `getMenuItemDisabledBackgroundColor()` |
| `setMenuItemDisabledBackgroundColor(color)` |
| `getMenuItemForegroundColor()` |
| `setMenuItemForegroundColor(color)` |
| `getMenuItemDisabledForegroundColor()` |
| `setMenuItemDisabledForegroundColor(color)` |
| `getMenuItemSpacing()` |
| `setMenuItemSpacing(spacing)` |
| `getMenuItemIconWH()` |
| `setMenuItemIconWH(iconWH)` |
| `getMenuItemHeight()` |
| `setMenuItemHeight(height)` |
| `addMenu(menu)` |

## 样式

`FluPMenu` 在构造与主题切换时自动加载 `FluPMenu.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPMenu.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
- [FluToolTip](FluToolTip-zh-CN)
