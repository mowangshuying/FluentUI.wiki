# FluHyperLinkButton

> **Languages:** English | [简体中文](FluHyperLinkButton-zh-CN)

*Category: Buttons & Basics · [Controls catalog](Guide-04-Controls)*

## Overview

A hyperlink-style button rendered as accent-colored underlined text, used for navigation or opening URLs. It inherits `QPushButton` and keeps standard click semantics.

Inherits: `FluHyperLinkButton` → `QPushButton`.

## Usage

```cpp
#include "controls/FluHyperLinkButton.h"

auto* w = new FluHyperLinkButton(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluHyperLinkButton(const QString& linkUrl, QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `const QString& linkUrl() const` |
| `void setLinkUrl(const QString& linkUrl)` |

## Styling

`FluHyperLinkButton` loads `FluHyperLinkButton.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHyperLinkButton.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluRepeatButton](FluRepeatButton)
- [FluDropDownButton](FluDropDownButton)
