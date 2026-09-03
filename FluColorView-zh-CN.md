# FluColorView

> **语言：** [English](FluColorView) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

完整取色对话框：渐变区 + 色相条 + 手柄，输出所选颜色。

继承：`FluColorView` → `QDialog`。

## 用法

```cpp
#include "controls/FluColorView.h"

auto* w = new FluColorView(this);
```

## API
### 公有槽
| 槽 |
|---|
| `hasFocus()` |
| `toInt()` |
| `toInt()` |
| `toInt()` |
| `setValue(value)` |

### 公有方法
| 方法 |
|---|
| `setMouseTracking(true)` |
| `new QHBoxLayout(this)` |
| `new QWidget(this)` |
| `setObjectName("windowMask")` |
| `initContentWidget()` |
| `setWindowFlags(Qt::FramelessWindowHint)` |
| `setAttribute(Qt::WA_TranslucentBackground)` |
| `installEventFilter(this)` |
| `onThemeChanged()` |
| `new QFrame(this)` |
| `setObjectName("centerWidget")` |
| `setFixedSize(320, 460)` |
| `addWidget(m_widget, 1, Qt::AlignCenter)` |
| `setContentsMargins(5, 5, 5, 5)` |
| `setLayout(m_contentWidgetLayout)` |
| `setFixedSize(256, 256)` |
| `setFixedSize(45, 256)` |
| `addWidget(colorViewGradient)` |
| `addWidget(colorViewVHandle)` |
| `addLayout(hLayout)` |
| `setFixedHeight(17)` |
| `addWidget(colorViewHHandle)` |
| `setLabelStyle(FluLabelStyle::BodyTextBlockStyle)` |
| `setFixedWidth(50)` |
| `setText("0")` |
| `setFixedSize(120, 35)` |
| `addWidget(rLabel)` |
| `addWidget(rEdit)` |
| `addStretch()` |
| `addLayout(hLayout)` |
| `setLabelStyle(FluLabelStyle::BodyTextBlockStyle)` |
| `setFixedWidth(50)` |
| `setText("0")` |
| `setFixedSize(120, 35)` |
| `addWidget(gLabel)` |
| `addWidget(gEdit)` |
| `addStretch()` |
| `addLayout(hLayout)` |
| `setLabelStyle(FluLabelStyle::BodyTextBlockStyle)` |
| `setFixedWidth(50)` |
| `setText("0")` |
| `setFixedSize(120, 35)` |
| `addWidget(bLabel)` |
| `addWidget(bEdit)` |
| `addStretch()` |
| `addLayout(hLayout)` |
| `setFixedWidth(150)` |
| `setFixedWidth(150)` |
| `addWidget(okBtn)` |
| `addWidget(cancelBtn)` |
| `addLayout(hLayout)` |
| `accept()` |
| `reject()` |
| `setColor(color)` |
| `onRgbValueChanged()` |
| `onRgbValueChanged()` |
| `onRgbValueChanged()` |
| `clearFocus()` |
| `clearFocus()` |
| `clearFocus()` |
| `getColor()` |
| `clearFocus()` |
| `clearFocus()` |
| `clearFocus()` |
| `initFrom(this)` |
| `QPainter painter(this)` |
| `drawPrimitive(QStyle::PE_Widget, &opt, &painter, this)` |

## 样式

`FluColorView` 在构造与主题切换时自动加载 `FluColorView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluColorView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
