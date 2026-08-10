# FluProgressRing

> **Languages:** English | [简体中文](FluProgressRing-zh-CN)

## Overview

`FluProgressRing` is a circular (ring-shaped) progress indicator that supports both **determinate** and **indeterminate** modes. It renders an arc on a circular track using custom `paintEvent` drawing, with options for percentage text display and transparent/opaque track backgrounds.

**Base class:** `FluWidget`
**Header:** `#include "controls/FluProgressRing.h"`

Key characteristics:
- Default size: **60 x 60 px** (set in constructor via `setFixedSize`).
- **Adaptive pen width:** the stroke scales with the ring size via `qBound(3.0, minWH * 0.1, 6.0)`, so small rings (25px/30px) stay coordinated and large rings don't look thin.
- **Determinate mode:** draws an arc proportional to `curValue` within the `[minValue, maxValue]` range. Updates transition smoothly over **200 ms (OutCubic)** via `QPropertyAnimation` — no instant jumps.
- **Indeterminate mode:** (`setWorking(true)`) draws a single ~90° (25%) arc segment that rotates **clockwise continuously** via an infinite-loop `QPropertyAnimation` (**1200 ms, Linear**, 0→360 with wrap-around) — no jumps and no manual timer.
- Optional percentage text in the center (`setShowText(true)`).
- Track visibility toggle: transparent (default) or visible gray ring (`setTransparentTrack`).
- Theme-aware colors via QSS: a `FluProgressRing.qss` exists for Light / Dark / AtomOneDark themes, injecting colors through the `qproperty-progressColor` / `qproperty-trackColor` / `qproperty-textColor` properties.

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

// Drive progress with a timer or signal; values transition smoothly.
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

### Overriding colors in code

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setWorking(true);

// Override the theme-provided colors programmatically.
progressRing->setProgressColor(QColor(255, 0, 0));
progressRing->setTrackColor(QColor(200, 200, 200));
progressRing->setTextColor(QColor(0, 0, 0));
```

## API

### Public Methods

| Method | Description |
|---|---|
| `void setMinMaxValue(int minValue, int maxValue)` | Set the value range. Default is `0..100`. |
| `void setCurValue(int curValue)` | Set the current progress value. Animates smoothly to the new value (200 ms OutCubic). |
| `int getCurValue()` | Get the current progress value. |
| `void setWorking(bool isWorking)` | `true` = indeterminate spinning mode; `false` = determinate mode. |
| `bool getWorking()` | Returns `true` if in indeterminate spinning mode. |
| `void setShowText(bool isShowText)` | `true` = display percentage text in the center; `false` = no text. |
| `bool getShowText()` | Returns `true` if percentage text is shown. |
| `void setTransparentTrack(bool isTransparentTrack)` | `true` = track ring is invisible (default); `false` = track ring is a visible gray circle. |
| `bool getTransparentTrack()` | Returns `true` if the track is transparent. |
| `QColor getProgressColor() const` | Get the progress (arc) color. |
| `void setProgressColor(const QColor& color)` | Set the progress (arc) color. Overrides the theme-provided value. |
| `QColor getTrackColor() const` | Get the track ring color. |
| `void setTrackColor(const QColor& color)` | Set the track ring color. |
| `QColor getTextColor() const` | Get the percentage text color. |
| `void setTextColor(const QColor& color)` | Set the percentage text color. |

The three color pairs (`getProgressColor`/`setProgressColor`, `getTrackColor`/`setTrackColor`, `getTextColor`/`setTextColor`) are exposed as internal `Q_PROPERTY` entries (`progressColor`, `trackColor`, `textColor`), so they can be set either from QSS via `qproperty-*` or from code.

### Inherited from `FluWidget`

All standard `FluWidget` / `QWidget` methods are available:
- `setFixedSize(int w, int h)` -- default is 60x60, but can be changed to any square size.
- `resize()`, `move()`, etc.

## Styling / QSS

`FluProgressRing` renders with custom `paintEvent`, but colors are no longer hard-coded. The control loads a theme-specific **`FluProgressRing.qss`** on construction and reloads it on `onThemeChanged()` when the theme switches. The QSS injects colors through Qt `qproperty-*` selectors, which are read by `paintEvent`:

```css
/* stylesheet/light/FluProgressRing.qss */
FluProgressRing {
    qproperty-progressColor: rgb(0, 90, 158);
    qproperty-trackColor: rgb(229, 229, 229);
    qproperty-textColor: rgb(26, 26, 26);
}
```

**Theme colors (injected via QSS):**

| Theme | progressColor | trackColor | textColor |
|---|---|---|---|
| Light | `rgb(0, 90, 158)` | `rgb(229, 229, 229)` | `rgb(26, 26, 26)` |
| Dark | `rgb(118, 185, 237)` | `rgb(60, 60, 60)` | `rgb(255, 255, 255)` |
| AtomOneDark | `rgb(82, 139, 255)` | `rgb(60, 60, 60)` | `rgb(255, 255, 255)` |

To customize colors, either:
- Override the QSS file (or call `FluStyleSheetUtils::setQssByFileName()` with a custom path), or
- Call the `setProgressColor()` / `setTrackColor()` / `setTextColor()` methods in code — these override the QSS-injected values.

## Notes

1. **Size flexibility** -- The default size is 60x60 px, but you can call `setFixedSize()` to any size. The ring auto-scales based on `min(width, height)`.
2. **Indeterminate animation** -- When `setWorking(true)` is called, a single ~90° arc segment rotates continuously around the circle. The rotation is driven by an infinite-loop `QPropertyAnimation` (**1200 ms, Linear**). The angle range is `0..360` and wraps 360 back to 0 (the same visual angle), so there is **no jump** and **no manual timer** — the previous 3 ms `QTimer` approach has been removed. The arc rotates **clockwise**.
3. **Determinate transition** -- `setCurValue()` animates from the current value to the target over **200 ms** with an `OutCubic` easing curve, so progress bars glide smoothly instead of jumping. While `setWorking(true)` is active, `setCurValue()` does not animate.
4. **Adaptive pen width** -- The stroke width is `qBound(3.0, minWH * 0.1, 6.0)`. Small rings (e.g. 25px/30px) get a thinner, coordinated pen instead of a fixed 6 px.
5. **Percentage text** -- Only shown in determinate mode (`getWorking() == false`) and only when `getShowText() == true`. The text format is `"{value}%"` computed as `curValue * 100 / (maxValue - minValue)`.
6. **Related control** -- The Gallery also demonstrates `FluBusyProgressRing`, a separate control for a multi-dot spinning busy indicator (see `ProgressRingPageCode3.md`).
7. **No signals** -- `FluProgressRing` does not emit progress-related signals. Use polling (`getCurValue()`) or drive updates from your own timer/signal.