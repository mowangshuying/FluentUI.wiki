# FluScrollBar

> **语言：** [English](FluScrollBar) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

自绘 Fluent 滚动条，由 `FluScrollBarTrunk`、`FluScrollBarHandle`、`FluScrollBarArrowButton` 组成，暴露 `value` 与颜色属性。

继承：`FluScrollBar` → `FluWidget`。

## 用法

```cpp
#include "controls/FluScrollBar.h"

auto* w = new FluScrollBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScrollBar(Qt::Orientation orientation, QAbstractScrollArea* scrollArea = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `value` | `int` | `getValue` | `setValue` | `` |
| `trunkBackgroundColor` | `QColor` | `getTrunkBackgroundColor` | `setTrunkBackgroundColor` | `` |
| `handleBackgroundColor` | `QColor` | `getHandleBackgroundColor` | `setHandleBackgroundColor` | `` |
| `handleHoverColor` | `QColor` | `getHandleHoverColor` | `setHandleHoverColor` | `` |

### 信号
| 信号 |
|---|
| `void valueRangeChanged(int minValue, int maxValue)` |
| `void valueChanged(int value)` |

### 公有槽
| 槽 |
|---|
| `void OnPageUp()` |
| `void OnPageDown()` |
| `void expand()` |
| `void collapse()` |
| `void onOpacityAnimationChanged(const QVariant& value)` |
| `void onThemeChanged()` |
| `void onTimerTimeout()` |
| `void onAutoHideTimeout()` |
| `void onContentScrolled()` |
| `void fadeIn()` |

### 公有方法
| 方法 |
|---|
| `Qt::Orientation getOrientation()` |
| `int getMaxValue()` |
| `int getMinValue()` |
| `void setRangeValue(int minValue, int maxValue)` |
| `void scrollCurrentValue(int value)` |
| `void scrollBy(int delta)` |
| `void animateToValue(int targetValue, int duration = 200, QEasingCurve::Type curve = QEasingCurve::OutCubic)` |
| `int getValue()` |
| `void setValue(int value)` |
| `int getPadding()` |
| `void setPadding(int padding)` |
| `int getPageStep()` |
| `void setPageStep(int pageStep)` |
| `int getTrunkLen()` |
| `bool atTrunk(const QPoint& pos)` |
| `int getSlideWayLen()` |
| `void setHideScrollBar(bool isHideScrollBar)` |
| `bool isHideScrollBar()` |
| `void adjustScrollBarPosAndSize(QSize scrollAreaSize)` |
| `QScrollBar* getOriginalScrollBar()` |
| `void hideOriginalScrollBar()` |
| `void adjustHandlePos()` |
| `void adjustHandleSize()` |
| `QColor getTrunkBackgroundColor()` |
| `void setTrunkBackgroundColor(QColor color)` |
| `QColor getHandleBackgroundColor()` |
| `void setHandleBackgroundColor(QColor color)` |
| `QColor getHandleHoverColor()` |
| `void setHandleHoverColor(QColor color)` |

## 样式

`FluScrollBar` 在构造与主题切换时自动加载 `FluScrollBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluScrollBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
