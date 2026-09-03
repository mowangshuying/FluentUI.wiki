# FluMSNavigationItem

> **Languages:** English | [简体中文](FluMSNavigationItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A navigation item of `FluMSNavigationView` (icon + text) with selected-state styling and click-to-switch behavior.

Inherits: `FluMSNavigationItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluMSNavigationItem.h"

auto* w = new FluMSNavigationItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluMSNavigationItem(QWidget* parent = nullptr)` | Constructor. |
| `FluMSNavigationItem(FluAwesomeType awesomeType, QString text, QString key, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setAwesomeType(FluAwesomeType type)` |
| `FluAwesomeType getAwesomeType()` |
| `void setText(QString text)` |
| `QString getText()` |
| `void setKey(QString key)` |
| `QString getKey()` |
| `void setSelected(bool isSelected)` |
| `bool getSelected()` |
| `void setParentView(FluMSNavigationView* parentView)` |
| `FluMSNavigationView* getParentView()` |

## Styling

`FluMSNavigationItem` loads `FluMSNavigationItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluMSNavigationItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
