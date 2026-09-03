# FluScaleButton

> **语言：** [English](FluScaleButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

悬停与按下时通过属性动画放大/缩小的按钮，提供缩放式触感反馈。

继承：`FluScaleButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluScaleButton.h"

auto* w = new FluScaleButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScaleButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void initTimer()` |
| `void scaleByPercentage(float scale)` |

## 样式

`FluScaleButton` 在构造与主题切换时自动加载 `FluScaleButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluScaleButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
