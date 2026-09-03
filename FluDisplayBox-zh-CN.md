# FluDisplayBox

> **语言：** [English](FluDisplayBox) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

Gallery 示例容器：标题 + 描述 + 实时控件区 + 承载示例源码的 `FluCodeExpander`，`setCodeByPath()` 加载代码示例。

继承：`FluDisplayBox` → `FluWidget`。

## 用法

```cpp
#include "controls/FluDisplayBox.h"

auto* w = new FluDisplayBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDisplayBox(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setTitle(QString title)` |
| `QVBoxLayout* getBodyLayout()` |
| `QWidget* getBodyWidget()` |
| `FluCodeExpander* getCodeExpander()` |
| `void setCodeByPath(QString fileName)` |
| `void setBodyWidgetFixedHeight(int height)` |

## 样式

`FluDisplayBox` 在构造与主题切换时自动加载 `FluDisplayBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDisplayBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
