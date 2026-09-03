# FluHNavigationSettingsItem

> **Languages:** English | [简体中文](FluHNavigationSettingsItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A settings item pinned at the end of the horizontal navigation bar.

Inherits: `FluHNavigationSettingsItem` → `FluHNavigationItem`.

## Usage

```cpp
#include "controls/FluHNavigationSettingsItem.h"

auto* w = new FluHNavigationSettingsItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationSettingsItem(QWidget* parent = nullptr)` | Constructor. |
| `FluHNavigationSettingsItem(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluHNavigationSettingsItem` loads `FluHNavigationSettingsItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHNavigationSettingsItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
