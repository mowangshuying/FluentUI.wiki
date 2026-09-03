# FluDisplayIconBox

> **Languages:** English | [简体中文](FluDisplayIconBox-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A display box variant specialized for showcasing a single icon (`FluAwesomeType` or emoji), used by the icon gallery page.

Inherits: `FluDisplayIconBox` → `FluWidget`.

## Usage

```cpp
#include "controls/FluDisplayIconBox.h"

auto* w = new FluDisplayIconBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluDisplayIconBox(QWidget* parent = nullptr)` | Constructor. |
| `FluDisplayIconBox(FluAwesomeType type, QWidget* parent = nullptr)` | Constructor. |
| `FluDisplayIconBox(FluEmoijType type, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setSelected(bool isSelected)` |
| `FluAwesomeType getAwesomeType()` |
| `FluEmoijType getEmoijType()` |

## Styling

`FluDisplayIconBox` loads `FluDisplayIconBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluDisplayIconBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
