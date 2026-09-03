# FluVNavigationSettingsItem

> **Languages:** English | [简体中文](FluVNavigationSettingsItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A settings item pinned at the bottom of the vertical navigation rail.

Inherits: `FluVNavigationSettingsItem` → `FluVNavigationItem`.

## Usage

```cpp
#include "controls/FluVNavigationSettingsItem.h"

auto* w = new FluVNavigationSettingsItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationSettingsItem(QIcon icon, QString text, QWidget* parent = nullptr)` | Constructor. |
| `FluVNavigationSettingsItem(FluAwesomeType awesomeType, QString text, QWidget* parent)` | Constructor. |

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
| `void setItemWidth(int width) override` |
| `void setItemHeight(int height) override` |
| `QLabel* getLabel()` |
| `void hideLabel()` |
| `void showLabel()` |
| `void updateAllItemsStyleSheet()` |
| `void updateItemsStyleSheet()` |
| `void updateSelected(bool b)` |
| `void clearAllItemsSelectState()` |

## Styling

`FluVNavigationSettingsItem` loads `FluVNavigationSettingsItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVNavigationSettingsItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
