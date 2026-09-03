# FluCompleterMenu

> **语言：** [English](FluCompleterMenu) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluRoundMenu` 子类，在行编辑器下方展示自动补全候选项。

继承：`FluCompleterMenu` → `FluRoundMenu`。

## 用法

```cpp
#include "controls/FluCompleterMenu.h"

auto* w = new FluCompleterMenu(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCompleterMenu(FluAutoSuggestBox* autoSuggestBox, QWidget* parent = nullptr)` | 构造函数。 |
| `FluCompleterMenu(QString title, FluAwesomeType iconType, QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void updateActions(std::vector<QString> strs)` |
| `void popup(QPoint pos)` |

## 样式

`FluCompleterMenu` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
