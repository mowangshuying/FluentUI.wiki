# FluSystemTrayIcon

> **语言：** [English](FluSystemTrayIcon) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QSystemTrayIcon` 包装类，接线托盘图标、提示与 `FluSystemTrayMenu` 右键菜单。

继承：`FluSystemTrayIcon` → `QSystemTrayIcon`。

## 用法

```cpp
#include "controls/FluSystemTrayIcon.h"

auto* w = new FluSystemTrayIcon(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSystemTrayIcon(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `FluSystemTrayMenu* getSystemTrayMenu()` |

## 样式

`FluSystemTrayIcon` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
