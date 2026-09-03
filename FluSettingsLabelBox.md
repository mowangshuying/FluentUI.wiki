# FluSettingsLabelBox

> **Languages:** English | [简体中文](FluSettingsLabelBox-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A settings row container (icon + title + description + right-side widget) used to build settings pages.

Inherits: `FluSettingsLabelBox` → `FluWidget`.

## Usage

```cpp
#include "controls/FluSettingsLabelBox.h"

auto* w = new FluSettingsLabelBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSettingsLabelBox(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setIcon(QIcon icon)` |
| `void setTitleInfo(QString title, QString info)` |
| `void setVersion(QString version)` |

## Styling

`FluSettingsLabelBox` loads `FluSettingsLabelBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSettingsLabelBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
