# FluThread

> **Languages:** English | [简体中文](FluThread-zh-CN)

*Category: Layout & Container · [Controls catalog](Guide-04-Controls)*

## Overview

A `QThread` wrapper accepting a `std::function` body (`FluThreadFunc`), simplifying ad-hoc worker threads.

Inherits: `FluThread` → `QThread`.

## Usage

```cpp
#include "controls/FluThread.h"

auto* w = new FluThread(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluThread(QObject* parent = nullptr)` | Constructor. |

### Public Methods
| Method |
|---|
| `void start(FluThreadFunc createFunc, FluThreadFunc runFunc, FluThreadFunc destoryFunc)` |
| `void run()` |

## Styling

`FluThread` has no dedicated QSS file; it inherits styling from its base class / parent container or paints itself in `paintEvent`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluFlowLayout](FluFlowLayout)
- [FluDockManager](FluDockManager)
- [FluHScrollView](FluHScrollView)
- [FluVScrollView](FluVScrollView)
- [FluFWScrollView](FluFWScrollView)
