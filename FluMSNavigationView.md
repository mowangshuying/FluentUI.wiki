# FluMSNavigationView

> **Languages:** English | [简体中文](FluMSNavigationView-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A Microsoft-Store-style navigation shell: left `FluMSNavigationItem` list + stacked page area (`FluStackedLayout`), with icon/text items and selection sync.

Inherits: `FluMSNavigationView` → `FluWidget`.

## Usage

```cpp
#include "controls/FluMSNavigationView.h"

auto* w = new FluMSNavigationView(this);
```

## API
### Public Methods
| Method |
|---|
| `setLayout(m_layout)` |
| `new QWidget(this)` |
| `new FluVScrollView(this)` |
| `new QWidget(this)` |
| `setLayout(m_topLayout)` |
| `setLayout(m_bottomLayout)` |
| `addWidget(m_topWrapWidget)` |
| `addWidget(m_scrollView)` |
| `addWidget(m_bottomWrapWidget)` |
| `setObjectName("topWrapWidget")` |
| `setObjectName("vScrollView")` |
| `setObjectName("bottomWrapWidget")` |
| `setContentsMargins(0, 4, 0, 4)` |
| `setContentsMargins(4, 0, 4, 0)` |
| `setContentsMargins(4, 0, 4, 0)` |
| `setContentsMargins(4, 0, 4, 0)` |
| `setAlignment(Qt::AlignTop)` |
| `setAlignment(Qt::AlignTop)` |
| `setAlignment(Qt::AlignTop)` |
| `setAlignment(Qt::AlignBottom)` |
| `setFixedWidth(75)` |
| `onThemeChanged()` |
| `setParentView(this)` |
| `case FluMSNavigationItemPosition::Top: addItemToTopLayout(item)` |
| `case FluMSNavigationItemPosition::Mid: addItemToMidLayout(item)` |
| `case FluMSNavigationItemPosition::Bottom: addItemToBottomLayout(item)` |
| `addWidget(item, 0, Qt::AlignTop)` |
| `addWidget(item, 0, Qt::AlignTop)` |
| `addWidget(item, 0, Qt::AlignTop)` |
| `for (int i = 0; i < m_topLayout->count()` |
| `setSelected(false)` |
| `count()` |
| `setSelected(false)` |
| `for (int i = 0; i < m_bottomLayout->count()` |
| `setSelected(false)` |
| `setSelected(true)` |
| `initFrom(this)` |
| `QPainter painter(this)` |
| `drawPrimitive(QStyle::PE_Widget, &opt, &painter, this)` |

## Styling

`FluMSNavigationView` loads `FluMSNavigationView.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluMSNavigationView.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
- [FluHNavigationItem](FluHNavigationItem)
