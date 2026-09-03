# FluTerminalWidget

> **Languages:** English | [简体中文](FluTerminalWidget-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A `QTextEdit`-based terminal-style widget with monospace rendering and key handling for console-like output.

Inherits: `FluTerminalWidget` → `QTextEdit`.

## Usage

```cpp
#include "controls/FluTerminalWidget.h"

auto* w = new FluTerminalWidget(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTerminalWidget()` | Constructor. |

### Public Slots
| Slot |
|---|
| `void onReadyReadStandardOutput()` |
| `void onReadyReadStandardError()` |

## Styling

`FluTerminalWidget` loads `FluTerminalWidget.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTerminalWidget.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluStar](FluStar)
- [FluTriangle](FluTriangle)
