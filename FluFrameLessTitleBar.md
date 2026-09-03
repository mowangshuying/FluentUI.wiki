# FluFrameLessTitleBar

> **Languages:** English | [简体中文](FluFrameLessTitleBar-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

The title bar of framelesshelper windows: exposes `titleLabelAlignment`, min/max/close buttons and `extended`/`hideWhenClose` properties.

Inherits: `FluFrameLessTitleBar` → `QWidget`.

## Usage

```cpp
#include "controls/FluFrameLessTitleBar.h"

auto* w = new FluFrameLessTitleBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluFrameLessTitleBar(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `titleLabelAlignment` | `Qt::Alignment` | `titleLabelAlignment` | `setTitleLabelAlignment` | `titleLabelAlignmentChanged` |
| `minimizeButton` | `QPushButton*` | `minimizeButton` | `` | `` |
| `maximizeButton` | `QPushButton*` | `maximizeButton` | `` | `` |
| `closeButton` | `QPushButton*` | `closeButton` | `` | `` |
| `extended` | `bool` | `isExtended` | `setExtended` | `extendedChanged` |
| `hideWhenClose` | `bool` | `isHideWhenClose` | `setHideWhenClose` | `hideWhenCloseChanged` |
| `titleLabelVisible` | `bool` | `titleLabelVisible` | `setTitleLabelVisible` | `titleLabelVisibleChanged` |
| `windowIconSize` | `QSize` | `windowIconSize` | `setWindowIconSize` | `windowIconSizeChanged` |
| `windowIconVisible` | `bool` | `windowIconVisible` | `setWindowIconVisible` | `windowIconVisibleChanged` |
| `titleFont` | `QFont` | `titleFont` | `setTitleFont` | `titleFontChanged` |

### Signals
| Signal |
|---|
| `void extendedChanged()` |
| `void titleLabelAlignmentChanged()` |
| `void hideWhenCloseChanged()` |
| `void titleLabelVisibleChanged()` |
| `void windowIconSizeChanged()` |
| `void windowIconVisibleChanged()` |
| `void titleFontChanged()` |

### Public Methods
| Method |
|---|
| `Q_NODISCARD QRect windowIconRect() const` |
| `Q_NODISCARD bool windowIconVisible_real() const` |
| `Q_NODISCARD bool isInTitleBarIconArea(const QPoint& pos) const` |
| `Q_NODISCARD QFont defaultFont() const` |
| `Q_NODISCARD FontMetrics titleLabelSize() const` |
| `Q_NODISCARD int titleLabelMaxWidth() const` |
| `Q_SLOT void updateMaximizeButton()` |
| `Q_SLOT void updateTitleBarColor()` |
| `Q_SLOT void updateChromeButtonColor()` |
| `Q_SLOT void retranslateUi()` |
| `Q_NODISCARD bool mouseEventHandler(QMouseEvent* event)` |
| `Q_NODISCARD Qt::Alignment titleLabelAlignment() const` |
| `void setTitleLabelAlignment(const Qt::Alignment value)` |
| `ifndef Q_OS_MACOS Q_NODISCARD QPushButton* minimizeButton() const` |
| `Q_NODISCARD QPushButton* maximizeButton() const` |
| `Q_NODISCARD QPushButton* closeButton() const` |
| `endif Q_NODISCARD bool isExtended() const` |
| `void setExtended(const bool value)` |
| `Q_NODISCARD bool isHideWhenClose() const` |
| `void setHideWhenClose(const bool value)` |
| `Q_NODISCARD bool titleLabelVisible() const` |
| `void setTitleLabelVisible(const bool value)` |
| `Q_NODISCARD QSize windowIconSize() const` |
| `void setWindowIconSize(const QSize& value)` |
| `Q_NODISCARD bool windowIconVisible() const` |
| `void setWindowIconVisible(const bool value)` |
| `Q_NODISCARD QFont titleFont() const` |
| `void setTitleFont(const QFont& value)` |

## Styling

`FluFrameLessTitleBar` loads `FluFrameLessTitleBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluFrameLessTitleBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidget](FluFrameLessWidget)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx)
- [FluMSWindow](FluMSWindow)
- [FluWindowKitWidget](FluWindowKitWidget)
- [FluWindowKitWindow](FluWindowKitWindow)
