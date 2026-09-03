# FluCodeBox

> **Languages:** English | [简体中文](FluCodeBox-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A read-only code display widget (QScintilla-based via `FluScintilla`) with syntax highlighting.

Inherits: `FluCodeBox` → `QTextEdit`.

## Usage

```cpp
#include "controls/FluCodeBox.h"

auto* w = new FluCodeBox(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluCodeBox(QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void sizeChanged()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setCodeText(QString code)` |
| `ignore()` |

## Styling

`FluCodeBox` loads `FluCodeBox.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluCodeBox.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
