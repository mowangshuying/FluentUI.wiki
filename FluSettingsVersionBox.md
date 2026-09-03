# FluSettingsVersionBox

> **Languages:** English | [简体中文](FluSettingsVersionBox-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A version-info settings panel extending `FluExpander`, listing app/library version details.

Inherits: `FluSettingsVersionBox` → `FluExpander`.

## Usage

```cpp
#include "controls/FluSettingsVersionBox.h"

auto* w = new FluSettingsVersionBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSettingsVersionBox(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `QLabel* getTitleLabel()` |
| `QLabel* getInfoLabel()` |
| `QLabel* getVersionLabel()` |
| `QLabel* getIconLabel()` |
| `void addVSplitLine()` |
| `void addWidget(QWidget* widget)` |

## Styling

`FluSettingsVersionBox` loads `FluSettingsVersionBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSettingsVersionBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
