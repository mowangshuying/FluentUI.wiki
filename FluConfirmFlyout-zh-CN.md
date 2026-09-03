# FluConfirmFlyout

> **语言：** [English](FluConfirmFlyout) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

确认浮层（`FluVFlyout` 子类），展示问题与确认/取消按钮，锚定到调用方控件。

继承：`FluConfirmFlyout` → `FluVFlyout`。

## 用法

```cpp
#include "controls/FluConfirmFlyout.h"

auto* w = new FluConfirmFlyout(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluConfirmFlyout(QWidget* target, FluFlyoutPosition position = FluFlyoutPosition::Top)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setTitle(QString title)` |
| `void setInfo(QString info)` |
| `void setOk(QString ok)` |
| `void setCancel(QString cancel)` |

## 样式

`FluConfirmFlyout` 在构造与主题切换时自动加载 `FluConfirmFlyout.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluConfirmFlyout.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
