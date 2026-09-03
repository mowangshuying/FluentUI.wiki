# FluColorLabel

> **Languages:** English | [简体中文](FluColorLabel-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A `QLabel` rendering a color swatch, used to preview colors in pickers.

Inherits: `FluColorLabel` → `QLabel`.

## Usage

```cpp
#include "controls/FluColorLabel.h"

auto* w = new FluColorLabel(this);
```

## API
No additional members beyond the base class.

## Styling

`FluColorLabel` loads `FluColorLabel.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluColorLabel.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
