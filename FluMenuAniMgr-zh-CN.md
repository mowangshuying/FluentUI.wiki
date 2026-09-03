# FluMenuAniMgr

> **语言：** [English](FluMenuAniMgr) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

驱动圆角菜单展开/收起与子菜单滑动/淡入淡出动画的动画管理器。

继承：`FluMenuAniMgr` → `QObject`。

## 用法

```cpp
#include "controls/FluMenuAniMgr.h"

auto* w = new FluMenuAniMgr(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMenuAniMgr(FluRoundMenu* menu, FluMenuAniType aniType = FluMenuAniType::none)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `virtual void onValueChanged()` |
| `virtual void updateMenuViewport()` |

### 公有方法
| 方法 |
|---|
| `virtual QSize availableViewSize(QPoint pos)` |
| `virtual QPoint calcFinalPos(QPoint pos)` |
| `QSize getMenuSize()` |
| `virtual void exec(QPoint pos)` |
| `static FluMenuAniMgr* make(FluRoundMenu* roundMenu, FluMenuAniType type)` |

## 样式

`FluMenuAniMgr` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
