# FluIntValidator

> **语言：** [English](FluIntValidator) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QIntValidator` 子类，供数值输入框限制整数范围。

继承：`FluIntValidator` → `QIntValidator`。

## 用法

```cpp
#include "controls/FluIntValidator.h"

auto* w = new FluIntValidator(this);
```

## API
### 公有方法
| 方法 |
|---|
| `validate(input, pos)` |

## 样式

`FluIntValidator` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
