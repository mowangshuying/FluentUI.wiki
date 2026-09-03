# FluBorder

> **语言：** [English](FluBorder) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QLabel` 的带边框容器，可通过 `updateProperty()` 调整边框/背景颜色与宽度。

继承：`FluBorder` → `QLabel`。

## 用法

```cpp
#include "controls/FluBorder.h"

auto* w = new FluBorder(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluBorder(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void updateProperty(QString textColor, QString bgColor, QString borderWidth, QString borderColor)` |
| `void setBackGroundColor(QColor bgColor)` |
| `void setBorderWidth(int width)` |
| `void setBorderColor(QColor borderColor)` |
| `void setTextColor(QColor textColor)` |
| `bool isTransparentBackground()` |

## 样式

`FluBorder` 在构造与主题切换时自动加载 `FluBorder.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluBorder.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
