# FluVSplitLine

> **语言：** [English](FluVSplitLine) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

垂直细分隔线控件。

继承：`FluVSplitLine` → `FluWidget`。

## 用法

```cpp
#include "controls/FluVSplitLine.h"

auto* w = new FluVSplitLine(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVSplitLine(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluVSplitLine` 在构造与主题切换时自动加载 `FluVSplitLine.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVSplitLine.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
