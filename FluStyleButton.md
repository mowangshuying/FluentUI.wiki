# FluStyleButton

> **Languages:** English | [简体中文](FluStyleButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

An accent-styled primary button. Supports the `pill` boolean property switching between rounded-rectangle and fully-rounded pill shapes via the `[pill=true]` QSS selector.

Inherits: `FluStyleButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluStyleButton.h"

auto* w = new FluStyleButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluStyleButton(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `pill` | `bool` | `getPill` | `setPill` | `` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

## Styling

`FluStyleButton` loads `FluStyleButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluStyleButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
