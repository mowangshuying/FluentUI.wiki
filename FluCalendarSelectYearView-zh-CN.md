# FluCalendarSelectYearView

> **语言：** [English](FluCalendarSelectYearView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluCalendarView` 的年份网格页（每页 12 年跨度）。

继承：`FluCalendarSelectYearView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluCalendarSelectYearView.h"

auto* w = new FluCalendarSelectYearView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarSelectYearView(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `FluCalendarItem* getItem(int index)` |
| `void setYears(int year, int month)` |
| `void updateStyleSheet()` |
| `void gotoPreYears()` |
| `void gotoNextYears()` |
| `void getRange(int year, int& startYear, int& endYear)` |

## 样式

`FluCalendarSelectYearView` 在构造与主题切换时自动加载 `FluCalendarSelectYearView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCalendarSelectYearView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
