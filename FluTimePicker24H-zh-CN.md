# FluTimePicker24H

> **语言：** [English](FluTimePicker24H) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

由 时/分 两个 `FluLoopView` 列组成的 24 小时制时间选择器。

继承：`FluTimePicker24H` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTimePicker24H.h"

auto* w = new FluTimePicker24H(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimePicker24H(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluTimePicker24H` 在构造与主题切换时自动加载 `FluTimePicker24H.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTimePicker24H.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
