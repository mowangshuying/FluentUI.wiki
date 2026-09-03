# FluTimePickerViewMask

> **语言：** [English](FluTimePickerViewMask) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

时间选择器弹出视图使用的点击外部关闭遮罩层。

继承：`FluTimePickerViewMask` → `QWidget`。

## 用法

```cpp
#include "controls/FluTimePickerViewMask.h"

auto* w = new FluTimePickerViewMask(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimePickerViewMask(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void enterChanged(int index, QEnterEvent* event)` |
| `void leaveChanged(int index, QEvent* event)` |
| `void wheelChanged(int index, QWheelEvent* event)` |

### 公有方法
| 方法 |
|---|
| `void addItem(QString text, int w, int h)` |
| `void setItemText(int index, QString text)` |
| `void paintBackground(QPainter& painter)` |
| `void paintText(QPainter& painter)` |

## 样式

`FluTimePickerViewMask` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
