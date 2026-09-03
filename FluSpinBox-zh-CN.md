# FluSpinBox

> **语言：** [English](FluSpinBox) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QSpinBox` 的整数微调框，应用 Fluent QSS 与主题化上下按钮。

继承：`FluSpinBox` → `QSpinBox`。

## 用法

```cpp
#include "controls/FluSpinBox.h"

auto* w = new FluSpinBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSpinBox(QWidget* parent = nullptr)` | 构造函数。 |

## 样式

`FluSpinBox` 在构造与主题切换时自动加载 `FluSpinBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSpinBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
