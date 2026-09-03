# FluTextEdit

> **语言：** [English](FluTextEdit) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QTextEdit` 的多行文本编辑器，带 Fluent 焦点/悬停样式与主题化滚动条。

继承：`FluTextEdit` → `QTextEdit`。

## 用法

```cpp
#include "controls/FluTextEdit.h"

auto* w = new FluTextEdit(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTextEdit(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `bool getAutoAdjustSize()` |
| `void setAutoAdjustSize(bool isAdjustSize)` |

## 样式

`FluTextEdit` 在构造与主题切换时自动加载 `FluTextEdit.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTextEdit.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
- [FluAutoSuggestBox](FluAutoSuggestBox-zh-CN)
