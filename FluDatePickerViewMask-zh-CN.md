# FluDatePickerViewMask

> **语言：** [English](FluDatePickerViewMask) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluDatePickerView` 背后的半透明遮罩层，点击外部区域时关闭弹层。

继承：`FluDatePickerViewMask` → `QWidget`。

## 用法

```cpp
#include "controls/FluDatePickerViewMask.h"

auto* w = new FluDatePickerViewMask(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDatePickerViewMask(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void enterChanged(int nIndex, QEnterEvent* event)` |
| `void leaveChanged(int nIndex, QEvent* event)` |
| `void wheelChanged(int nIndex, QWheelEvent* event)` |

### 公有方法
| 方法 |
|---|
| `void addItem(QString text, int width, int height)` |
| `void setItemText(int index, QString text)` |
| `void paintBackground(QPainter& painter)` |
| `void paintText(QPainter& painter)` |

## 样式

`FluDatePickerViewMask` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
