# FluMenu

> **语言：** [English](FluMenu) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

应用 Fluent QSS 的 `QMenu`（圆角、主题化条目高亮）。

继承：`FluMenu` → `QMenu`。

## 用法

```cpp
#include "controls/FluMenu.h"

auto* w = new FluMenu(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMenu(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addAction(FluAction* action)` |

## 样式

`FluMenu` 在构造与主题切换时自动加载 `FluMenu.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluMenu.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
- [FluToolTip](FluToolTip-zh-CN)
