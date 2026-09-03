# FluHRadioGroupBox

> **Languages:** English | [简体中文](FluHRadioGroupBox-zh-CN)

*Category: Toggles & Selection · [Controls catalog](Guide-04-Controls)*

## Overview

A `QGroupBox` whose radio-button children are laid out horizontally, providing a Fluent-styled horizontal option group.

Inherits: `FluHRadioGroupBox` → `QGroupBox`.

## Usage

```cpp
#include "controls/FluHRadioGroupBox.h"

auto* w = new FluHRadioGroupBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHRadioGroupBox(QWidget* parent = nullptr)` | Constructor. |
| `FluHRadioGroupBox(QString title, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void addRadioButton(FluRadioButton* radioButton)` |

## Styling

`FluHRadioGroupBox` loads `FluHRadioGroupBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHRadioGroupBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluCheckBox](FluCheckBox)
- [FluRadioButton](FluRadioButton)
- [FluToggleSwitch](FluToggleSwitch)
- [FluSegmented](FluSegmented)
- [FluSegmentedItem](FluSegmentedItem)
