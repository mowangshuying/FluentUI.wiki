# FluMenuBar

> **语言：** [English](FluMenuBar) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

应用 Fluent QSS 的 `QMenuBar`。

继承：`FluMenuBar` → `QMenuBar`。

## 用法

```cpp
#include "controls/FluMenuBar.h"

auto* w = new FluMenuBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMenuBar(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluMenuBar` 在构造与主题切换时自动加载 `FluMenuBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluMenuBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
- [FluHNavigationItem](FluHNavigationItem-zh-CN)
