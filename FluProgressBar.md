# FluProgressBar

> **Languages:** English | [简体中文](FluProgressBar-zh-CN)

## Overview

`FluProgressBar` is a horizontal progress indicator that supports both **determinate** (known progress) and **indeterminate** (unknown duration) modes. It follows the WinUI 3 progress bar specification with custom painting -- a 3 px tall bar, 1 px centered track, dual-chunk staggered animation for indeterminate mode, and smooth value transitions for determinate mode.

**Base class:** `QProgressBar`
**Header:** `#include "controls/FluProgressBar.h"`

Key characteristics:
- Fixed height: **3 px** (set in constructor).
- **Determinate mode:** smooth animated fill (167 ms OutCubic transition on `setValue`).
- **Indeterminate mode:** two staggered sliding chunks with a 2.0 s cycle using a WinUI 3 spline approximation.
- **State colors:** Normal (accent blue), Paused (yellow `#FCE100`), Error (red).
- Cross-fade transition (167 ms) when switching between determinate and indeterminate modes.
- Theme-aware colors update automatically on theme change.

## Usage

### Determinate progress bar

```cpp
#include "controls/FluProgressBar.h"

auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);
progressBar->setValue(75);  // 75% filled with smooth animation
```

### Indeterminate progress bar

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);
progressBar->setWorking(true);  // activates dual-chunk sliding animation
```

### Switching between modes

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);

// Start in indeterminate mode
progressBar->setWorking(true);

// Later, when progress is known:
progressBar->setWorking(false);
progressBar->setValue(60);  // smoothly animates to 60%
```

### State indication (Normal / Paused / Error)

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);
progressBar->setValue(45);

// Mark as paused (yellow)
progressBar->setState(FluProgressBar::State::Paused);

// Mark as error (red)
progressBar->setState(FluProgressBar::State::Error);

// Back to normal (accent color)
progressBar->setState(FluProgressBar::State::Normal);
```

### Using standard QProgressBar range

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setRange(0, 200);  // inherited from QProgressBar
progressBar->setValue(100);     // 50% progress
```

## API

### Enum -- `FluProgressBar::State`

| Value | Description | Visual |
|---|---|---|
| `Normal` | Default operational state | Accent color fill |
| `Paused` | Operation paused by user | Yellow (`#FCE100`) fill |
| `Error` | Operation encountered an error | Red fill (theme-dependent) |

### Public Methods

| Method | Description |
|---|---|
| `void setValue(int value)` | Set the progress value. Animates smoothly (167 ms) from the current position. Overrides `QProgressBar::setValue` to drive the internal animation. |
| `void setWorking(bool working)` | `true` = indeterminate mode (dual-chunk animation); `false` = determinate mode. Cross-fades between modes over 167 ms. |
| `bool isWorking() const` | Returns `true` if in indeterminate mode. |
| `void setState(State state)` | Set the visual state (Normal / Paused / Error). |
| `State getState() const` | Get the current state. |

### Inherited from `QProgressBar`

All standard `QProgressBar` methods are available:
- `setRange(int minimum, int maximum)` -- default is `0..100`.
- `setMinimum(int)` / `setMaximum(int)`
- `value()` -- current value.
- `setTextVisible(bool)` -- text display is disabled by default.

### Qt Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `animProgress` | `double` | read/write (internal) | Normalized [0, 1] animated progress value driving the paint. |
| `determinateOpacity` | `double` | read/write (internal) | Opacity of the determinate fill during mode transition. |

## Styling / QSS

`FluProgressBar` uses custom `paintEvent` rendering, so most visual properties are controlled in code rather than QSS. The QSS file (`FluProgressBar.qss`) provides baseline styling that is largely overridden by the custom painter.

**Theme colors (painted directly):**

| Theme | Track | Fill (Normal) | Fill (Paused) | Fill (Error) |
|---|---|---|---|---|
| Light | `rgba(0,0,0,114)` | `rgb(0,90,158)` | `#FCE100` | `rgb(121,35,39)` |
| Dark | `rgba(255,255,255,139)` | `rgb(118,185,237)` | `#FCE100` | `rgb(255,153,164)` |
| AtomOneDark | `rgba(255,255,255,139)` | `rgb(82,139,255)` | `#FCE100` | `rgb(255,153,164)` |

**Geometry (WinUI 3 spec):**
- Bar height: 3 px (full widget height)
- Track: 1 px centered line, corner radius 0.5
- Fill / chunks: full 3 px height, corner radius 1.5
- Indeterminate chunk width: 40% of bar width

## Notes

1. **Height is fixed** -- the constructor calls `setFixedHeight(3)`. Do not resize vertically; the custom painter assumes a 3 px height.
2. **Text is hidden** -- `setTextVisible(false)` is called in the constructor. The custom painter does not render text labels.
3. **Indeterminate animation runs on a QTimer** at 16 ms intervals (~60 fps). The timer starts when `setWorking(true)` is called and stops when `setWorking(false)` is called.
4. **`setValue` is ignored in indeterminate mode** -- calling `setValue` while `isWorking() == true` updates the underlying `QProgressBar` value but does not affect the visual display until `setWorking(false)` is called.
5. **Cross-fade** -- when toggling between determinate and indeterminate modes, both representations are painted simultaneously with complementary opacities that transition over 167 ms.
6. **Thread safety** -- like all QWidget subclasses, `FluProgressBar` must only be accessed from the GUI thread.
