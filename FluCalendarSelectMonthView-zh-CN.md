# FluCalendarSelectMonthView

> **语言：** [English](FluCalendarSelectMonthView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluCalendarView` 的月份网格页（12 个月份块）。

继承：`FluCalendarSelectMonthView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluCalendarSelectMonthView.h"

auto* w = new FluCalendarSelectMonthView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarSelectMonthView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setYearMonth(int year, int month)` |
| `void updateStyleSheet()` |
| `QDate getPreYear()` |
| `QDate getNextYear()` |
| `void gotoPreYear()` |
| `void gotoNextYear()` |
| `FluCalendarItem* getItem(int index)` |

## 样式

`FluCalendarSelectMonthView` 在构造与主题切换时自动加载 `FluCalendarSelectMonthView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCalendarSelectMonthView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
