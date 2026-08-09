# FluProgressRing

> **Languages:** English | [简体中文](FluProgressRing-zh-CN)

## Overview

`FluProgressRing` is a circular (ring-shaped) progress indicator that supports both **determinate** and **indeterminate** modes. It renders an arc on a circular track using custom `paintEvent` drawing, with options for percentage text display and transparent/opaque track backgrounds.

**Base class:** `FluWidget`
**Header:** `#include "controls/FluProgressRing.h"`

Key characteristics:
- Default size: **60 x 60 px** (set in constructor via `setFixedSize`).
- Track stroke width: **6 px**, round cap and join style.
- **Determinate mode:** draws an arc proportional to `curValue` within the `[minValue, maxValue]` range.
- **Indeterminate mode:** (`setWorking(true)`) draws a spinning arc (25% of the circle) that rotates continuously via a 3 ms timer.
- Optional percentage text in the center (`setShowText(true)`).
- Track visibility toggle: transparent (default) or visible gray ring.
- Theme-aware colors: different accent colors for Light / Dark / AtomOneDark themes.

## Usage

### Indeterminate progress ring (spinning)

```cpp
#include "controls/FluProgressRing.h"

auto progressRing = new FluProgressRing(parentWidget);
progressRing->move(50, 50);
progressRing->setWorking(true);
```

### Determinate progress ring with percentage text

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->move(50, 50);
progressRing->setShowText(true);

// Drive progress with a timer or signal
QTimer* timer = new QTimer(parentWidget);
timer->setInterval(100);
timer->start();

int times = 0;
QObject::connect(timer, &QTimer::timeout, [&]() {
    times = (times + 1) % 100;
    progressRing->setCurValue(times);
});
```

### Small determinate ring

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setFixedSize(30, 30);
progressRing->setShowText(true);
progressRing->setCurValue(85);
```

### Toggle track background visibility

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setWorking(true);

// Show a visible gray track ring (instead of transparent)
progressRing->setTransparentTrack(false);

// Hide the track (default behavior)
progressRing->setTransparentTrack(true);
```

### Custom value range

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setMinMaxValue(0, 200);
progressRing->setCurValue(150);  // 75% progress
```

## API

### Public Methods

| Method | Description |
|---|---|
| `void setMinMaxValue(int minValue, int maxValue)` | Set the value range. Default is `0..100`. |
| `void setCurValue(int curValue)` | Set the current progress value. Triggers a repaint. |
| `int getCurValue()` | Get the current progress value. |
| `void setWorking(bool isWorking)` | `true` = indeterminate spinning mode; `false` = determinate mode. |
| `bool getWorking()` | Returns `true` if in indeterminate spinning mode. |
| `void setShowText(bool isShowText)` | `true` = display percentage text in the center; `false` = no text. |
| `bool getShowText()` | Returns `true` if percentage text is shown. |
| `void setTransparentTrack(bool isTransparentTrack)` | `true` = track ring is invisible (default); `false` = track ring is a visible gray circle. |
| `bool getTransparentTrack()` | Returns `true` if the track is transparent. |

### Inherited from `FluWidget`

All standard `FluWidget` / `QWidget` methods are available:
- `setFixedSize(int w, int h)` -- default is 60x60, but can be changed to any square size.
- `resize()`, `move()`, etc.

## Styling / QSS

`FluProgressRing` uses fully custom `paintEvent` rendering. There is no separate `FluProgressRing.qss` file. All colors are set programmatically based on the current theme:

**Theme colors (painted directly):**

| Theme | Track (non-transparent) | Arc fill | Text color |
|---|---|---|---|
| Light | `rgb(211,211,211)` | `rgb(0,90,158)` | `black` |
| Dark | `rgb(154,154,154)` | `rgb(118,185,237)` | `white` |
| AtomOneDark | `rgb(154,154,154)` | `rgb(82,139,255)` | `white` |

To customize colors or stroke width, subclass `FluProgressRing` and override `paintEvent`.

## Notes

1. **Size flexibility** -- The default size is 60x60 px, but you can call `setFixedSize()` to any size. The ring auto-scales based on `min(width, height)`.
2. **Indeterminate animation** -- When `setWorking(true)` is called, a `QTimer` with 3 ms interval continuously rotates the starting angle of the arc. The arc covers 25% of the circle.
3. **Percentage text** -- Only shown in determinate mode (`getWorking() == false`) and only when `getShowText() == true`. The text format is `"{value}%"` computed as `curValue * 100 / (maxValue - minValue)`.
4. **Timer ownership** -- The working animation timer is created with the *parent* of the ring (not the ring itself). Ensure the parent outlives the ring or stop the timer before destruction.
5. **Related control** -- The Gallery also demonstrates `FluBusyProgressRing`, which is a separate control for a multi-dot spinning busy indicator (see `ProgressRingPageCode3.md`).
6. **No signals** -- `FluProgressRing` does not emit progress-related signals. Use polling (`getCurValue()`) or drive updates from your own timer/signal.
