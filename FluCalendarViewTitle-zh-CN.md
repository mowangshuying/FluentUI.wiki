# FluCalendarViewTitle

> **语言：** [English](FluCalendarViewTitle) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluCalendarView` 的标题栏，显示当前月份/年份并承载上一月/下一月导航按钮。

继承：`FluCalendarViewTitle` → `FluWidget`。

## 用法

```cpp
#include "controls/FluCalendarViewTitle.h"

auto* w = new FluCalendarViewTitle(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarViewTitle(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `FluPushButton* getYearMonthButton()` |
| `FluIconButton* getNextButton()` |
| `FluIconButton* getPreviousButton()` |
| `void setYearMonth(int year, int month)` |

## 样式

`FluCalendarViewTitle` 在构造与主题切换时自动加载 `FluCalendarViewTitle.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCalendarViewTitle.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
