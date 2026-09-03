# FluHSplitLine

> **语言：** [English](FluHSplitLine) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

水平细分隔线控件。

继承：`FluHSplitLine` → `FluWidget`。

## 用法

```cpp
#include "controls/FluHSplitLine.h"

auto* w = new FluHSplitLine(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHSplitLine(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluHSplitLine` 在构造与主题切换时自动加载 `FluHSplitLine.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHSplitLine.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
