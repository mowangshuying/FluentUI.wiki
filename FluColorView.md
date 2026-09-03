# FluColorView

> **Languages:** English | [简体中文](FluColorView-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A full color-picker dialog: gradient area + hue strip + handles, exposing the selected color.

Inherits: `FluColorView` → `QDialog`.

## Usage

```cpp
#include "controls/FluColorView.h"

auto* w = new FluColorView(this);
```

## API
### Public Slots
| Slot |
|---|
| `hasFocus()` |
| `toInt()` |
| `toInt()` |
| `toInt()` |
| `setValue(value)` |

### Public Methods
| Method |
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

## Styling

`FluColorView` loads `FluColorView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluColorView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
