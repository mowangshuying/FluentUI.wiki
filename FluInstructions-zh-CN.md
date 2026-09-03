# FluInstructions

> **语言：** [English](FluInstructions) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

继承 `FluExpander` 的说明面板：可折叠标题 + 富文本描述，常用于页面顶部。

继承：`FluInstructions` → `FluExpander`。

## 用法

```cpp
#include "controls/FluInstructions.h"

auto* w = new FluInstructions(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluInstructions(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `virtual void onClicked()` |

### 公有方法
| 方法 |
|---|
| `QLabel* getTitleLabel()` |
| `void setTitleLabelText(QString text)` |
| `void addTitleContent(QString title, QString content, bool isAdd = true)` |
| `void addVSplitLine(bool isAdd = true)` |
| `count()` |
| `widget()` |
| `height()` |
| `spacing()` |
| `bottom()` |

## 样式

`FluInstructions` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
