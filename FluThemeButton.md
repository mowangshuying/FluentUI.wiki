# FluThemeButton

> **Languages:** English | [简体中文](FluThemeButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A button that cycles the application theme (light / dark / atomOneDark) by calling `FluThemeUtils::setTheme()` on click.

Inherits: `FluThemeButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluThemeButton.h"

auto* w = new FluThemeButton(this);
```

## API
### Signals
| Signal |
|---|
| `void clickedThemeButton()` |

### Public Methods
| Method |
|---|
| `setSizePolicy(QSizePolicy::Fixed, QSizePolicy::Fixed)` |
| `setMouseTracking(true)` |
| `setAttribute(Qt::WA_Hover)` |
| `setTheme(FluTheme::Dark)` |
| `setTheme(FluTheme::AtomOneDark)` |
| `setTheme(FluTheme::Light)` |
| `onThemeChanged()` |
| `emit clickedThemeButton()` |
| `onThemeChanged()` |
| `onThemeChanged()` |

## Styling

`FluThemeButton` loads `FluThemeButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluThemeButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluHyperLinkButton](FluHyperLinkButton)
- [FluRepeatButton](FluRepeatButton)
