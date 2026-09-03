# FluDatePicker

> **语言：** [English](FluDatePicker) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

由 月/日/年 三个 `FluLoopView` 列组成的日期选择器，展开后显示循环滚动列，确认后提交所选日期。

继承：`FluDatePicker` → `FluWidget`。

## 用法

```cpp
#include "controls/FluDatePicker.h"

auto* w = new FluDatePicker(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDatePicker(QWidget* parent = nullptr)` | 构造函数。 |
| `FluDatePicker(bool isYMD, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluDatePicker` 在构造与主题切换时自动加载 `FluDatePicker.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDatePicker.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
