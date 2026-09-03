# FluTimePickerAP

> **语言：** [English](FluTimePickerAP) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

12 小时制时间选择器，由 时/分 `FluLoopView` 列与 `FluAmPmView` 上下午列组成。

继承：`FluTimePickerAP` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTimePickerAP.h"

auto* w = new FluTimePickerAP(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimePickerAP(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluTimePickerAP` 在构造与主题切换时自动加载 `FluTimePickerAP.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTimePickerAP.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
