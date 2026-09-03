# FluWindowkitButton

> **Languages:** English | [简体中文](FluWindowkitButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A title-bar window-control button (minimize/maximize/close) with separate normal/checked/disabled icons, used by `FluWindowKitTitleBar`.

Inherits: `FluWindowkitButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluWindowkitButton.h"

auto* w = new FluWindowkitButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluWindowkitButton(QWidget *parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `iconNormal` | `QIcon` | `iconNormal` | `setIconNormal` | `` |
| `iconChecked` | `QIcon` | `iconChecked` | `setIconChecked` | `` |
| `iconDisabled` | `QIcon` | `iconDisabled` | `setIconDisabled` | `` |

### Signals
| Signal |
|---|
| `void doubleClicked()` |

### Public Methods
| Method |
|---|
| `void init()` |
| `QIcon iconNormal() const` |
| `void setIconNormal(const QIcon &icon)` |
| `QIcon iconChecked() const` |
| `void setIconChecked(const QIcon &icon)` |
| `QIcon iconDisabled() const` |
| `void setIconDisabled(const QIcon &icon)` |
| `void reloadIcon()` |
| `void checkStateSet() override` |

## Styling

`FluWindowkitButton` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
