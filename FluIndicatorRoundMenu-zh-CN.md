# FluIndicatorRoundMenu

> **语言：** [English](FluIndicatorRoundMenu) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluRoundMenu` 变体，可勾选条目通过 `FluIndicatorMenuItemDeleage` 显示勾选标记。

继承：`FluIndicatorRoundMenu` → `FluRoundMenu`。

## 用法

```cpp
#include "controls/FluIndicatorRoundMenu.h"

auto* w = new FluIndicatorRoundMenu(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluIndicatorRoundMenu(QWidget* parent = nullptr)` | 构造函数。 |
| `FluIndicatorRoundMenu(QString title, FluAwesomeType iconType, QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void popup(QPoint pos)` |

## 样式

`FluIndicatorRoundMenu` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
