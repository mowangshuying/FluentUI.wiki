# FluCalendarSelectDayView

> **语言：** [English](FluCalendarSelectDayView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluCalendarView` 的日期网格页（7 列星期网格，单元格为 `FluCalendarItem`）。

继承：`FluCalendarSelectDayView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluCalendarSelectDayView.h"

auto* w = new FluCalendarSelectDayView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarSelectDayView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void gotoNextMonth()` |
| `void gotoPreMonth()` |
| `QDate getCurMonth()` |
| `void setParentView(FluCalendarView* view)` |
| `FluCalendarViewWeakTitle* getWeekTitle()` |
| `FluCalendarMonthView* getMonthView()` |

## 样式

`FluCalendarSelectDayView` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
