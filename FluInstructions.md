# FluInstructions

> **Languages:** English | [简体中文](FluInstructions-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

An instructions panel extending `FluExpander`: collapsible title + rich description text used at page tops.

Inherits: `FluInstructions` → `FluExpander`.

## Usage

```cpp
#include "controls/FluInstructions.h"

auto* w = new FluInstructions(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluInstructions(QWidget* parent = nullptr)` | Constructor. |

### Public Slots
| Slot |
|---|
| `virtual void onClicked()` |

### Public Methods
| Method |
|---|
| `QLabel* getTitleLabel()` |
| `void setTitleLabelText(QString text)` |
| `void addTitleContent(QString title, QString content, bool isAdd = true)` |
| `void addVSplitLine(bool isAdd = true)` |
| `count()` |
| `widget()` |
| `height()` |
| `spacing()` |
| `bottom()` |

## Styling

`FluInstructions` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
