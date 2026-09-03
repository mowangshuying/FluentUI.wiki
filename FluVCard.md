# FluVCard

> **Languages:** English | [简体中文](FluVCard-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical card widget (icon over title/body) built on `FluWidget`.

Inherits: `FluVCard` → `FluWidget`.

## Usage

```cpp
#include "controls/FluVCard.h"

auto* w = new FluVCard(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVCard(QWidget* parent = nullptr)` | Constructor. |
| `FluVCard(QPixmap icon, QString titleText, QString contextText, QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setIcon(QPixmap icon)` |

## Styling

`FluVCard` loads `FluVCard.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVCard.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
