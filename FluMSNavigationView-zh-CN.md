# FluMSNavigationView

> **语言：** [English](FluMSNavigationView) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

Microsoft Store 风格导航外壳：左侧 `FluMSNavigationItem` 列表 + 堆叠页面区（`FluStackedLayout`），图标/文本条目与选中状态联动。

继承：`FluMSNavigationView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluMSNavigationView.h"

auto* w = new FluMSNavigationView(this);
```

## API
### 公有方法
| 方法 |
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

## 样式

`FluMSNavigationView` 在构造与主题切换时自动加载 `FluMSNavigationView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluMSNavigationView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
- [FluHNavigationItem](FluHNavigationItem-zh-CN)
