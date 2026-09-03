# FluCalendarDatePicker

> **语言：** [English](FluCalendarDatePicker) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

按钮式日期入口，展示已选日期并打开 `FluCalendarView` 选择新日期。

继承：`FluCalendarDatePicker` → `QPushButton`。

## 用法

```cpp
#include "controls/FluCalendarDatePicker.h"

auto* w = new FluCalendarDatePicker(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarDatePicker(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void selectedDate(QDate date)` |

### 公有槽
| 槽 |
|---|
| `void onClicked()` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QDate getCurDate()` |
| `void setCurDate(QDate date)` |

## 样式

`FluCalendarDatePicker` 在构造与主题切换时自动加载 `FluCalendarDatePicker.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCalendarDatePicker.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
