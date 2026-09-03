# FluScrollBar

> **Languages:** English | [简体中文](FluScrollBar-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A custom Fluent scrollbar composed of `FluScrollBarTrunk`, `FluScrollBarHandle` and `FluScrollBarArrowButton`; exposes `value` and color properties.

Inherits: `FluScrollBar` → `FluWidget`.

## Usage

```cpp
#include "controls/FluScrollBar.h"

auto* w = new FluScrollBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluScrollBar(Qt::Orientation orientation, QAbstractScrollArea* scrollArea = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `value` | `int` | `getValue` | `setValue` | `` |
| `trunkBackgroundColor` | `QColor` | `getTrunkBackgroundColor` | `setTrunkBackgroundColor` | `` |
| `handleBackgroundColor` | `QColor` | `getHandleBackgroundColor` | `setHandleBackgroundColor` | `` |
| `handleHoverColor` | `QColor` | `getHandleHoverColor` | `setHandleHoverColor` | `` |

### Signals
| Signal |
|---|
| `void valueRangeChanged(int minValue, int maxValue)` |
| `void valueChanged(int value)` |

### Public Slots
| Slot |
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

### Public Methods
| Method |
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

## Styling

`FluScrollBar` loads `FluScrollBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluScrollBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
