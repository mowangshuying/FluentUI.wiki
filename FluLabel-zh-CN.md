# FluLabel

> **语言：** [English](FluLabel) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QLabel` 子类，应用 Fluent 默认字体/颜色。

继承：`FluLabel` → `QLabel`。

## 用法

```cpp
#include "controls/FluLabel.h"

auto* w = new FluLabel(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluLabel(QWidget* parent = nullptr)` | 构造函数。 |
| `FluLabel(FluLabelStyle style, QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setLabelStyle(FluLabelStyle style)` |

## 样式

`FluLabel` 在构造与主题切换时自动加载 `FluLabel.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluLabel.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
