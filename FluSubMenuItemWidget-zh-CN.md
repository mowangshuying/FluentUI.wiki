# FluSubMenuItemWidget

> **语言：** [English](FluSubMenuItemWidget) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

在父级圆角菜单展开/收起动画中渲染子菜单标题行的内嵌控件。

继承：`FluSubMenuItemWidget` → `QWidget`。

## 用法

```cpp
#include "controls/FluSubMenuItemWidget.h"

auto* w = new FluSubMenuItemWidget(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSubMenuItemWidget(FluRoundMenu* menu, QListWidgetItem* item, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void showMenuSig(QListWidgetItem* item)` |

### 公有方法
| 方法 |
|---|
| `QListWidgetItem* getItem()` |
| `FluRoundMenu* getMenu()` |

## 样式

`FluSubMenuItemWidget` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
