# FluHScrollView

> **语言：** [English](FluHScrollView) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

水平 `QScrollArea`，带样式化滚动条，用于横向可滚动内容条。

继承：`FluHScrollView` → `QScrollArea`。

## 用法

```cpp
#include "controls/FluHScrollView.h"

auto* w = new FluHScrollView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHScrollView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QHBoxLayout* getMainLayout()` |

## 样式

`FluHScrollView` 在构造与主题切换时自动加载 `FluHScrollView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHScrollView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
- [FluScrollArea](FluScrollArea-zh-CN)
