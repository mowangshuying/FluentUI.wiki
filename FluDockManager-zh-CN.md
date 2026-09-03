# FluDockManager

> **语言：** [English](FluDockManager) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

集成 ADS（`ads::CDockManager`）的停靠管理器，支持主题切换的可停靠面板布局。

继承：`FluDockManager` → `ads::CDockManager`。

## 用法

```cpp
#include "controls/FluDockManager.h"

auto* w = new FluDockManager(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDockManager(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluDockManager` 在构造与主题切换时自动加载 `FluDockManager.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDockManager.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
- [FluScrollArea](FluScrollArea-zh-CN)
