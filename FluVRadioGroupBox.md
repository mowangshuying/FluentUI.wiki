# FluVRadioGroupBox

> **Languages:** English | [简体中文](FluVRadioGroupBox-zh-CN)

*Category: Toggles & Selection · [Controls catalog](Guide-04-Controls)*

## Overview

A `QGroupBox` whose radio-button children are laid out vertically, providing a Fluent-styled vertical option group.

Inherits: `FluVRadioGroupBox` → `QGroupBox`.

## Usage

```cpp
#include "controls/FluVRadioGroupBox.h"

auto* w = new FluVRadioGroupBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVRadioGroupBox(QWidget* parent = nullptr)` | Constructor. |
| `FluVRadioGroupBox(QString title, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addRadioButton(FluRadioButton* radioButton)` |

## Styling

`FluVRadioGroupBox` loads `FluVRadioGroupBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVRadioGroupBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluCheckBox](FluCheckBox)
- [FluRadioButton](FluRadioButton)
- [FluToggleSwitch](FluToggleSwitch)
- [FluSegmented](FluSegmented)
- [FluSegmentedItem](FluSegmentedItem)
