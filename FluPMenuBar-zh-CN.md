# FluPMenuBar

> **语言：** [English](FluPMenuBar) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

属性化绘制的菜单栏：以 Q_PROPERTY 暴露常规/选中/按下/禁用状态的条目颜色，不依赖 QSS。

继承：`FluPMenuBar` → `QMenuBar`。

## 用法

```cpp
#include "controls/FluPMenuBar.h"

auto* w = new FluPMenuBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPMenuBar(QWidget *parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `ppMenuBarItemNormalBackgroundColor` | `QColor` | `getMenuBarItemNormalBackgroundColor` | `setMenuBarItemNormalBackgroundColor` | `` |
| `ppMenuBarItemSelectedBackgroundColor` | `QColor` | `getMenuBarItemSelectedBackgroundColor` | `setMenuBarItemSelectedBackgroundColor` | `` |
| `ppMenuBarItemPressedBackgroundColor` | `QColor` | `getMenuBarItemPressedBackgroundColor` | `setMenuBarItemPressedBackgroundColor` | `` |
| `ppMenuBarItemDisabledBackgroundColor` | `QColor` | `getMenuBarItemDisabledBackgroundColor` | `setMenuBarItemDisabledBackgroundColor` | `` |
| `ppMenuBarItemForegroundColor` | `QColor` | `getMenuBarItemForegroundColor` | `setMenuBarItemForegroundColor` | `` |
| `ppMenuBarItemIconWH` | `int` | `getMenuBarItemIconWH` | `setMenuBarItemIconWH` | `` |
| `ppMenuBarItemMargin` | `int` | `getMenuBarItemMargin` | `setMenuBarItemMargin` | `` |
| `ppMenuBarItemHeight` | `int` | `getMenuBarItemHeight` | `setMenuBarItemHeight` | `` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setPMenuBarFontSize(int size)` |
| `getMenuBarItemNormalBackgroundColor()` |
| `getMenuBarItemSelectedBackgroundColor()` |
| `getMenuBarItemPressedBackgroundColor()` |
| `getMenuBarItemDisabledBackgroundColor()` |
| `getMenuBarItemForegroundColor()` |
| `getMenuBarItemMargin()` |
| `getMenuBarItemIconWH()` |
| `getMenuBarItemHeight()` |
| `setMenuBarItemNormalBackgroundColor(color)` |
| `setMenuBarItemSelectedBackgroundColor(color)` |
| `setMenuBarItemPressedBackgroundColor(color)` |
| `setMenuBarItemDisabledBackgroundColor(color)` |
| `setMenuBarItemForegroundColor(color)` |
| `setMenuBarItemMargin(margin)` |
| `setMenuBarItemIconWH(iconWH)` |
| `setMenuBarItemHeight(height)` |

## 样式

`FluPMenuBar` 在构造与主题切换时自动加载 `FluPMenuBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPMenuBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluHNavigationItem](FluHNavigationItem-zh-CN)
