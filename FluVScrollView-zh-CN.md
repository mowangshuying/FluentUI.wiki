# FluVScrollView

> **语言：** [English](FluVScrollView) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `FluScrollArea` 的垂直滚动视图，Gallery 页面使用的标准可滚动页面容器。

继承：`FluVScrollView` → `FluScrollArea`。

## 用法

```cpp
#include "controls/FluVScrollView.h"

auto* w = new FluVScrollView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVScrollView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QVBoxLayout* getMainLayout()` |
| `void addSpacing(int size)` |
| `void setSpacing(int spacing)` |
| `void setAlignment(Qt::Alignment alignment)` |

## 样式

`FluVScrollView` 在构造与主题切换时自动加载 `FluVScrollView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVScrollView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
- [FluScrollArea](FluScrollArea-zh-CN)
