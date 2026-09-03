# FluTextEditWrap

> **语言：** [English](FluTextEditWrap) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

包裹 `FluTextEdit` 的容器，附加 Fluent 卡片边框与可选标题，常用于设置类页面。

继承：`FluTextEditWrap` → `QWidget`。

## 用法

```cpp
#include "controls/FluTextEditWrap.h"

auto* w = new FluTextEditWrap(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTextEditWrap(FluTextEdit* parent = nullptr)` | 构造函数。 |

## 样式

`FluTextEditWrap` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluAutoSuggestBox](FluAutoSuggestBox-zh-CN)
