# FluColorFlyout

> **语言：** [English](FluColorFlyout) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

承载颜色选择视图的浮层，锚定到目标控件进行取色。

继承：`FluColorFlyout` → `FluWidget`。

## 用法

```cpp
#include "controls/FluColorFlyout.h"

auto* w = new FluColorFlyout(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluColorFlyout(QWidget* targetWidget)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void colorChanged(QColor color)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addColorButton(FluColorButton* colorBtn, int row, int col)` |
| `void addColorButton(FluColorButton* colorBtn)` |
| `void addCustomButton(QWidget* widget)` |

## 样式

`FluColorFlyout` 在构造与主题切换时自动加载 `FluColorFlyout.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluColorFlyout.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
