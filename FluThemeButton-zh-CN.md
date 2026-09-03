# FluThemeButton

> **语言：** [English](FluThemeButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

点击时调用 `FluThemeUtils::setTheme()` 在 light / dark / atomOneDark 之间切换应用主题的按钮。

继承：`FluThemeButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluThemeButton.h"

auto* w = new FluThemeButton(this);
```

## API
### 信号
| 信号 |
|---|
| `void clickedThemeButton()` |

### 公有方法
| 方法 |
|---|
| `setSizePolicy(QSizePolicy::Fixed, QSizePolicy::Fixed)` |
| `setMouseTracking(true)` |
| `setAttribute(Qt::WA_Hover)` |
| `setTheme(FluTheme::Dark)` |
| `setTheme(FluTheme::AtomOneDark)` |
| `setTheme(FluTheme::Light)` |
| `onThemeChanged()` |
| `emit clickedThemeButton()` |
| `onThemeChanged()` |
| `onThemeChanged()` |

## 样式

`FluThemeButton` 在构造与主题切换时自动加载 `FluThemeButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluThemeButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
