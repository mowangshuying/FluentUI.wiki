# FluExpander

> **Languages:** English | [简体中文](FluExpander-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A collapsible container: a header row toggles an animated expand/collapse of the content area; `contentHeight` property drives the animation and emits `contentHeightChanged`.

Inherits: `FluExpander` → `FluWidget`.

## Usage

```cpp
#include "controls/FluExpander.h"

auto* w = new FluExpander(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluExpander(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `contentHeight` | `int` | `getContentHeight` | `setContentHeight` | `contentHeightChanged` |

### Signals
| Signal |
|---|
| `void contentHeightChanged()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |
| `virtual void onClicked()` |

### Public Methods
| Method |
|---|
| `bool getDown()` |
| `void setDown(bool isDown)` |
| `void setTopRadius0(bool isTopRadius0)` |
| `QHBoxLayout* getWrap1Layout()` |
| `QVBoxLayout* getWrap2Layout()` |
| `QSize sizeHint() const` |
| `int getContentHeight() const` |
| `void setContentHeight(int newContentHeight)` |

## Styling

`FluExpander` loads `FluExpander.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluExpander.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
