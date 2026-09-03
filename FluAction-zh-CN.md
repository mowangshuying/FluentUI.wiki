# FluAction

> **语言：** [English](FluAction) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QAction` 子类，携带图标/文本/快捷键与载荷键，用于统一构建菜单。

继承：`FluAction` → `QAction`。

## 用法

```cpp
#include "controls/FluAction.h"

auto* w = new FluAction(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluAction(QObject* parent = nullptr)` | 构造函数。 |
| `FluAction(QString text, QObject* parent = nullptr)` | 构造函数。 |
| `FluAction(QIcon icon, QString text, QObject* parent = nullptr)` | 构造函数。 |
| `FluAction(FluAwesomeType type, QString text, QObject* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `FluAwesomeType getAwesomeType()` |
| `void setAwesomeType(FluAwesomeType type)` |
| `void setListWidgetItem(QListWidgetItem* item)` |
| `QListWidgetItem* getListWidgetItem()` |

## 样式

`FluAction` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
