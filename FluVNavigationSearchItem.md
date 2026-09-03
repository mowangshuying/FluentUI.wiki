# FluVNavigationSearchItem

> **Languages:** English | [简体中文](FluVNavigationSearchItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A search-box item embedded in the vertical navigation rail.

Inherits: `FluVNavigationSearchItem` → `FluVNavigationItem`.

## Usage

```cpp
#include "controls/FluVNavigationSearchItem.h"

auto* w = new FluVNavigationSearchItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationSearchItem(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void itemClicked()` |
| `void currentTextChanged(QString text)` |

### Public Slots
| Slot |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setItemWidth(int width) override` |
| `void setItemHeight(int height) override` |
| `void hideSearchButton()` |
| `void hideSearchEdit()` |
| `void updateSearchKeys(std::vector<QString> keys)` |

## Styling

`FluVNavigationSearchItem` loads `FluVNavigationSearchItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVNavigationSearchItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
