# FluCodeSyntaxHighlighter

> **Languages:** English | [简体中文](FluCodeSyntaxHighlighter-zh-CN)

*Category: Media & Graphics · [Controls catalog](Guide-04-Controls)*

## Overview

A `QSyntaxHighlighter` applying Fluent-theme-aware token colors to plain text code views.

Inherits: `FluCodeSyntaxHighlighter` → `QSyntaxHighlighter`.

## Usage

```cpp
#include "controls/FluCodeSyntaxHighlighter.h"

auto* w = new FluCodeSyntaxHighlighter(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `explicit FluCodeSyntaxHighlighter(QTextDocument *parent = nullptr)` | Constructor. |

## Styling

`FluCodeSyntaxHighlighter` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluImageBox](FluImageBox)
- [FluGifBox](FluGifBox)
- [FluScintilla](FluScintilla)
- [FluTerminalWidget](FluTerminalWidget)
- [FluStar](FluStar)
