# FluWindowKitTitleBar

> **Languages:** English | [简体中文](FluWindowKitTitleBar-zh-CN)

*Category: Chromeless Window · [Controls catalog](Guide-04-Controls)*

## Overview

The title bar of qwindowkit windows: icon/title area plus `FluWindowkitButton` min/max/close controls.

Inherits: `FluWindowKitTitleBar` → `QFrame`.

## Usage

```cpp
#include "controls/FluWindowKitTitleBar.h"

auto* w = new FluWindowKitTitleBar(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluWindowKitTitleBar(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void minimizeRequested()` |
| `void maximizeRequested(bool max = false)` |
| `void closeRequested()` |
| `void pinRequested(bool pin = false)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void init()` |
| `void insertDefaultSpace(int index)` |
| `QWidget* widgetAt(int index) const` |
| `void setWidgetAt(int index, QWidget* widget)` |
| `QWidget* takeWidgetAt(int index)` |
| `QPushButton* iconButton() const` |
| `QMenuBar* menuBar()` |
| `QLabel* titleLabel() const` |
| `QPushButton* themeButton()` |
| `QPushButton* pinButton()` |
| `QPushButton* minButton() const` |
| `QPushButton* maxButton() const` |
| `QPushButton* closeButton() const` |
| `void setMenuBar(QMenuBar* menu)` |
| `void setTitleLabel(QLabel* label)` |
| `void setIconButton(QPushButton* btn)` |
| `void setThemeButton(QPushButton* bin)` |
| `void setPinButton(QPushButton* btn)` |
| `void setMinButton(QPushButton* btn)` |
| `void setMaxButton(QPushButton* btn)` |
| `void setCloseButton(QPushButton* btn)` |
| `QMenuBar* takeMenuBar()` |
| `QLabel* takeTitleLabel()` |
| `QPushButton* takeIconButton()` |
| `QPushButton* takeThemeButton()` |
| `QPushButton* takePinButton()` |
| `QPushButton* takeMinButton()` |
| `QPushButton* takeMaxButton()` |
| `QPushButton* takeCloseButton()` |
| `QWidget* hostWidget()` |
| `void setHostWidget(QWidget* w)` |
| `bool iconFollowWindow()` |
| `void setIconFollowWindow(bool value)` |
| `void titleChanged(const QString& text)` |
| `void iconChanged(const QIcon& icon)` |

## Styling

`FluWindowKitTitleBar` loads `FluWindowKitTitleBar.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluWindowKitTitleBar.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFrameLessWidget](FluFrameLessWidget)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx)
- [FluMSWindow](FluMSWindow)
- [FluWindowKitWidget](FluWindowKitWidget)
- [FluWindowKitWindow](FluWindowKitWindow)
