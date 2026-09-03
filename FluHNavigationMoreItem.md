# FluHNavigationMoreItem

> **Languages:** English | [简体中文](FluHNavigationMoreItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

The "more" overflow item of the horizontal navigation bar, collecting items that no longer fit.

Inherits: `FluHNavigationMoreItem` → `FluHNavigationItem`.

## Usage

```cpp
#include "controls/FluHNavigationMoreItem.h"

auto* w = new FluHNavigationMoreItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationMoreItem(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void itemClicked()` |

### Public Slots
| Slot |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void clearAllItemsSelectState()` |
| `void updateAllItemsStyleSheet()` |
| `void updateSelected(bool b)` |

## Styling

`FluHNavigationMoreItem` loads `FluHNavigationMoreItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHNavigationMoreItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
