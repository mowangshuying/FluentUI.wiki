# FluShortcutMenuItemDelegate

> **语言：** [English](FluShortcutMenuItemDelegate) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

在条目右侧对齐绘制快捷键文本的菜单委托变体。

继承：`FluShortcutMenuItemDelegate` → `FluMenuItemDelegate`。

## 用法

```cpp
#include "controls/FluShortcutMenuItemDelegate.h"

auto* w = new FluShortcutMenuItemDelegate(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluShortcutMenuItemDelegate(QObject *parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void paint(QPainter *painter, const QStyleOptionViewItem &option, const QModelIndex &index) const override` |

## 样式

`FluShortcutMenuItemDelegate` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
