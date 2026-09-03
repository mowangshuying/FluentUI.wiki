# FluCalendarItem

> **语言：** [English](FluCalendarItem) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

日历日网格中的单个日期单元格（基于 `QLabel`），处理常规/悬停/选中/今日等视觉状态。

继承：`FluCalendarItem` → `QLabel`。

## 用法

```cpp
#include "controls/FluCalendarItem.h"

auto* w = new FluCalendarItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCalendarItem(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有方法
| 方法 |
|---|
| `void setInfoText(QString infoText)` |
| `void setViewState(FluCalendarViewState viewState)` |
| `FluCalendarViewState getViewState()` |
| `QDate getCurDate()` |
| `void setCurDate(QDate curDate)` |

## 样式

`FluCalendarItem` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
