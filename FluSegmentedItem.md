# FluSegmentedItem

> **Languages:** English | [简体中文](FluSegmentedItem-zh-CN)

*Category: Toggles & Selection · [Controls catalog](Guide-04-Controls)*

## Overview

A single entry of `FluSegmented`, rendered as a `QPushButton` with icon/text support and selected-state styling.

Inherits: `FluSegmentedItem` → `QPushButton`.

## Usage

```cpp
#include "controls/FluSegmentedItem.h"

auto* w = new FluSegmentedItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSegmentedItem(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void ItemClicked(FluSegmentedItem* item)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluSegmentedItem` loads `FluSegmentedItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSegmentedItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluCheckBox](FluCheckBox)
- [FluRadioButton](FluRadioButton)
- [FluToggleSwitch](FluToggleSwitch)
- [FluSegmented](FluSegmented)
- [FluComboBox](FluComboBox)
