# FluCalendarView

> **语言：** [English](FluCalendarView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

日历面板，在 日/月/年 三级视图（`FluCalendarSelectDayView`、`...MonthView`、`...YearView`）间切换，顶部为 `FluCalendarViewTitle`。

继承：`FluCalendarView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluCalendarView.h"

auto* w = new FluCalendarView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarView(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void selectedDate(QDate date)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void switchSelectViewState(FluCalendarViewState state)` |
| `void switchSelectDayView()` |
| `void switchSelectMonthView()` |
| `void switchSelectYearView()` |
| `FluCalendarSelectDayView* getSelectDayView()` |
| `FluCalendarSelectMonthView* getSelectMonthView()` |
| `FluCalendarSelectYearView* getSelectYearView()` |
| `FluCalendarViewTitle* getViewTitle()` |
| `QDate getCurDate()` |
| `void setCurDate(QDate date)` |
| `FluCalendarViewState getViewState()` |
| `void setViewState(FluCalendarViewState viewState)` |

## 样式

`FluCalendarView` 在构造与主题切换时自动加载 `FluCalendarView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCalendarView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
