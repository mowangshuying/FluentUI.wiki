# FluDoubleSpinBox

> **语言：** [English](FluDoubleSpinBox) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QDoubleSpinBox` 的浮点微调框，应用 Fluent 样式。

继承：`FluDoubleSpinBox` → `QDoubleSpinBox`。

## 用法

```cpp
#include "controls/FluDoubleSpinBox.h"

auto* w = new FluDoubleSpinBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDoubleSpinBox(QWidget* parent = nullptr)` | 构造函数。 |

## 样式

`FluDoubleSpinBox` 在构造与主题切换时自动加载 `FluDoubleSpinBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDoubleSpinBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
