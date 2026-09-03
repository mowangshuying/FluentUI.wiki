# FluStackedLayoutWrap

> **Languages:** English | [简体中文](FluStackedLayoutWrap-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A helper `QObject` wrapping `FluStackedLayout` to expose it to widget composition (holds the layout and its host widget).

Inherits: `FluStackedLayoutWrap` → `QObject`.

## Usage

```cpp
#include "controls/FluStackedLayoutWrap.h"

auto* w = new FluStackedLayoutWrap(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluStackedLayoutWrap(QWidget* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void addWidget(const QString& str, QWidget* w)` |
| `int addWidget(QWidget* w)` |
| `void removeWidget(const QString& str, QWidget* w)` |
| `void setCurrentWidget(const QString& str)` |
| `QWidget* getWidget(const QString& str)` |
| `FluStackedLayout* layout() const` |

## Styling

`FluStackedLayoutWrap` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
