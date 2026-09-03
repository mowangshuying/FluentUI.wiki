# FluMenuItemDelegate

> **语言：** [English](FluMenuItemDelegate) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

菜单条目绘制基类（`QStyledItemDelegate`），以 Fluent 风格绘制图标、文本、快捷键与悬停/选中背景。

继承：`FluMenuItemDelegate` → `QStyledItemDelegate`。

## 用法

```cpp
#include "controls/FluMenuItemDelegate.h"

auto* w = new FluMenuItemDelegate(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMenuItemDelegate(QObject *parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `bool isSeparator(QModelIndex index) const` |
| `void paint(QPainter *painter, const QStyleOptionViewItem &option, const QModelIndex &index) const override` |

## 样式

`FluMenuItemDelegate` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
