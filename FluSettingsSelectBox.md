# FluSettingsSelectBox

> **Languages:** English | [简体中文](FluSettingsSelectBox-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A settings row with an embedded `FluComboBox` selector (`getComboBox()`), icon-driven.

Inherits: `FluSettingsSelectBox` → `FluWidget`.

## Usage

```cpp
#include "controls/FluSettingsSelectBox.h"

auto* w = new FluSettingsSelectBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSettingsSelectBox(QWidget* parent = nullptr)` | Constructor. |
| `FluSettingsSelectBox(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `FluComboBox* getComboBox()` |
| `void setIcon(QIcon icon)` |
| `void setIcon(FluAwesomeType awesomeType)` |
| `void setTitleInfo(QString title, QString info)` |
| `void hideInfoLabel()` |

## Styling

`FluSettingsSelectBox` loads `FluSettingsSelectBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSettingsSelectBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
