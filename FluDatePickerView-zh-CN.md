# FluDatePickerView

> **语言：** [English](FluDatePickerView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluDatePicker` 的弹出面板，承载三个循环列与确认/取消按钮。

继承：`FluDatePickerView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluDatePickerView.h"

auto* w = new FluDatePickerView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDatePickerView(QWidget* parent = nullptr)` | 构造函数。 |
| `FluDatePickerView(bool isYMD, QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `maskBackgroundColorEx` | `QColor` | `getMaskBackgroundColorEx` | `setMaskBackgroundColorEx` | `` |
| `maskTextColorEx` | `QColor` | `getMaskTextColorEx` | `setMaskTextColorEx` | `` |

### 信号
| 信号 |
|---|
| `void clickedOk()` |
| `void clickedCancel()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `setBackgroundColorEx(color)` |
| `getBackgroundColorEx()` |
| `setTextColorEx(color)` |
| `getTextColorEx()` |
| `int getMonth()` |
| `int getDay()` |
| `int getYear()` |
| `void setMonth(int month)` |
| `void setDay(int day)` |
| `void setYear(int year)` |
| `void updateTime()` |
| `int getMonthDays(int year, int month)` |
| `void setShadowEffect()` |

## 样式

`FluDatePickerView` 在构造与主题切换时自动加载 `FluDatePickerView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDatePickerView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
