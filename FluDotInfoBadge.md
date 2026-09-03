# FluDotInfoBadge

> **Languages:** English | [简体中文](FluDotInfoBadge-zh-CN)

*Category: Indicators & Info · [Controls catalog](Guide-04-Controls)*

## Overview

A small dot-style badge indicating unseen state, typically overlaid at a widget corner.

Inherits: `FluDotInfoBadge` → `FluWidget`.

## Usage

```cpp
#include "controls/FluDotInfoBadge.h"

auto* w = new FluDotInfoBadge(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDotInfoBadge(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void setTopRightMargin(int marginTop, int marginRight)` |
| `void moveTopRight()` |
| `static void setDotInfoBadge(QWidget* target, int marginTop, int marginRight)` |

## Styling

`FluDotInfoBadge` loads `FluDotInfoBadge.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDotInfoBadge.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluInfoBadge](FluInfoBadge)
- [FluProgressBar](FluProgressBar)
- [FluProgressRing](FluProgressRing)
- [FluRatingControl](FluRatingControl)
