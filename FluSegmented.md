# FluSegmented

> **Languages:** English | [简体中文](FluSegmented-zh-CN)

*Category: Toggles & Selection · [Controls catalog](Guide-04-Controls)*

## Overview

A WinUI segmented control container. Add `FluSegmentedItem` entries; exactly one item is selected at a time and the selection indicator slides between items.

Inherits: `FluSegmented` → `FluWidget`.

## Usage

```cpp
#include "controls/FluSegmented.h"

auto* w = new FluSegmented(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluSegmented(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onItemClicked(FluSegmentedItem* item)` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setCurrentItem(FluSegmentedItem* item)` |
| `void setCurrentItem(QString text)` |
| `FluSegmentedItem getCurrentItem()` |
| `void addWidget(FluSegmentedItem* item)` |
| `void insertWidget(int index, FluSegmentedItem* item)` |

## Styling

`FluSegmented` loads `FluSegmented.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluSegmented.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluCheckBox](FluCheckBox)
- [FluRadioButton](FluRadioButton)
- [FluToggleSwitch](FluToggleSwitch)
- [FluSegmentedItem](FluSegmentedItem)
- [FluComboBox](FluComboBox)
