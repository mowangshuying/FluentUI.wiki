# FluHCard

> **Languages:** English | [简体中文](FluHCard-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A horizontal card widget (icon + title + body text) built on `FluWidget`, identified by a key.

Inherits: `FluHCard` → `FluWidget`.

## Usage

```cpp
#include "controls/FluHCard.h"

auto* w = new FluHCard(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHCard(QWidget* parent = nullptr)` | Constructor. |
| `FluHCard(QPixmap icon, QString titleText, QString contextText, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void clicked(QString key)` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setKey(QString key)` |
| `QString getKey()` |

## Styling

`FluHCard` loads `FluHCard.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHCard.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
