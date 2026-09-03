# FluVFlyout

> **语言：** [English](FluVFlyout) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

锚定到目标控件的垂直浮层面板，是确认/颜色浮层的基类。

继承：`FluVFlyout` → `FluWidget`。

## 用法

```cpp
#include "controls/FluVFlyout.h"

auto* w = new FluVFlyout(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVFlyout(QWidget* target, FluFlyoutPosition position = FluFlyoutPosition::Top)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setShadowEffect()` |

## 样式

`FluVFlyout` 在构造与主题切换时自动加载 `FluVFlyout.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVFlyout.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
- [FluToolTip](FluToolTip-zh-CN)
