# FluSystemTrayMenu

> **语言：** [English](FluSystemTrayMenu) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluRoundMenu` 子类，用作 `FluSystemTrayIcon` 的右键菜单。

继承：`FluSystemTrayMenu` → `FluRoundMenu`。

## 用法

```cpp
#include "controls/FluSystemTrayMenu.h"

auto* w = new FluSystemTrayMenu(this);
```

## API
### 公有方法
| 方法 |
|---|
| `contentsMargins()` |
| `sizeHint()` |

## 样式

`FluSystemTrayMenu` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
