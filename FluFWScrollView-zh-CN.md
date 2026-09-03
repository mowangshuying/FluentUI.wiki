# FluFWScrollView

> **语言：** [English](FluFWScrollView) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `FluScrollArea` 的自由换行滚动视图，内容可双向流动。

继承：`FluFWScrollView` → `FluScrollArea`。

## 用法

```cpp
#include "controls/FluFWScrollView.h"

auto* w = new FluFWScrollView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluFWScrollView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `FluFlowLayout* getMainLayout()` |
| `void addWidget(QWidget* widget)` |
| `void setAlignment(Qt::Alignment alignment)` |

## 样式

`FluFWScrollView` 在构造与主题切换时自动加载 `FluFWScrollView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluFWScrollView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluScrollArea](FluScrollArea-zh-CN)
