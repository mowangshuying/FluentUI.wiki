# FluSlider

> **Languages:** English | [简体中文](FluSlider-zh-CN)

## Overview

`FluSlider` is a Fluent Design slider that inherits from `QSlider`. It adds:

- A **WinUI 3-style handle** painted in `paintEvent` (outer border ring + inner accent fill + shadow), with animated scale on hover/press.
- A **floating value tooltip** that appears while dragging or keyboard-adjusting.
- **Tick marks with numeric labels** (optional ruler-style, below horizontal / beside vertical).
- **Click-to-jump animation** — a pure click (without drag) animates the value smoothly to the target position.
- **Read-only mode** that blocks all user input while still allowing `setValue()` programmatically.
- Full QSS customization for the groove/sub-page/add-page, with the handle drawn programmatically to match WinUI 3 visuals.

## Usage

### Basic horizontal slider

```cpp
#include "controls/FluSlider.h"

auto hSlider = new FluSlider(this);
hSlider->setOrientation(Qt::Horizontal);
hSlider->setMinimum(0);
hSlider->setMaximum(100);
hSlider->setSingleStep(10);

connect(hSlider, &QSlider::valueChanged, [](int v) { qDebug() << v; });
```

### Vertical slider

```cpp
auto vSlider = new FluSlider(this);
vSlider->setOrientation(Qt::Vertical);
vSlider->setMinimum(0);
vSlider->setMaximum(100);
vSlider->setSingleStep(5);
vSlider->setFixedSize(24, 200);
```

### With tick marks

```cpp
auto tickSlider = new FluSlider(this);
tickSlider->setOrientation(Qt::Horizontal);
tickSlider->setMinimum(0);
tickSlider->setMaximum(100);
tickSlider->setSingleStep(10);
tickSlider->setTickMarkEnabled(true);
tickSlider->setTickMarkInterval(10);   // label every 10 units
tickSlider->setFixedWidth(300);
```

### Disabling the tooltip

```cpp
slider->setTooltipEnabled(false);
```

### Read-only display

```cpp
auto display = new FluSlider(this);
display->setReadOnly(true);
display->setMinimum(0);
display->setMaximum(100);
display->setValue(42);   // works — only user input is blocked
```

## API

### Constructors

| Method | Description |
|--------|-------------|
| `FluSlider(QWidget* parent = nullptr)` | Constructs a horizontal slider. |
| `FluSlider(Qt::Orientation orientation, QWidget* parent = nullptr)` | Constructs with a given orientation. |

### Public methods

| Method | Description |
|--------|-------------|
| `setTooltipEnabled(bool)` / `isTooltipEnabled()` | Show or hide the floating value tooltip during drag and keyboard adjustment. Default: `true`. |
| `setTickMarkEnabled(bool)` / `isTickMarkEnabled()` | Enable ruler-style tick marks with numeric labels. When enabled on a horizontal slider, the minimum height is increased to ~64px. Default: `false`. |
| `setTickMarkInterval(int)` / `getTickMarkInterval()` | Number of value units between tick labels. Endpoints are always drawn. Default: 10. |
| `setReadOnly(bool)` / `isReadOnly()` | Block mouse/keyboard input while keeping `setValue()` functional. Default: `false`. |
| `setHandleScale(qreal)` / `handleScale()` | Scale factor for the handle (animated internally on hover/press). Default: 1.0. |

### Q_PROPERTY

| Property | Type | Description |
|----------|------|-------------|
| `handleScale` | `qreal` | Animated handle scale, driven by `QPropertyAnimation` on enter/leave/press/release. |
| `animValue` | `int` | Animated value for click-to-jump transitions; backed by `QSlider::setValue`. |

### Inherited from `QSlider`

All standard `QSlider` methods remain available: `setMinimum`/`setMaximum`, `setSingleStep`, `setOrientation`, `setValue`, `value()`, `valueChanged(int)`, etc.

## Styling / QSS

`FluSlider.qss` styles the **groove** (track), **sub-page** (filled portion) and **add-page** (unfilled portion). The **handle is not styled via QSS** — it is drawn programmatically in `paintEvent` with theme-aware colors:

| Element | Light | Dark | AtomOneDark |
|---------|-------|------|-------------|
| Groove | `rgb(134,134,134)` | `rgb(154,154,154)` | (same) |
| Sub-page (filled) | `rgb(0,90,158)` | `rgb(118,185,237)` | accent |
| Handle fill (inner) | `rgb(0,90,158)` | `rgb(118,185,237)` | `rgb(82,139,255)` |
| Handle border (outer) | `rgb(255,255,255)` | `rgb(69,69,69)` | `rgb(44,48,54)` |

Minimum dimensions via QSS: horizontal `150×20px`, vertical `20×150px`.

Disabled state: groove faded to dark gray; handle fill/border dimmed.

## Notes

- The handle animates to ~1.2× scale on hover and ~0.9× on press, then smoothly returns to 1.0× (150ms `OutCubic`).
- A pure click (movement < 4px) triggers an animated value jump (200ms) rather than an instant `setValue`. A drag sets the value directly for maximum responsiveness.
- The tooltip appears as a frameless top-level `QLabel` with `Qt::Tool | Qt::FramelessWindowHint | Qt::WindowStaysOnTopHint`. Its stylesheet is updated per-theme in `updateTooltipStyle()`.
- Auto-hide: after keyboard adjustment, the tooltip auto-hides after 1 second if not dragging.
- When `readOnly` is `true`, all mouse/key events are ignored (`event->ignore()`), but `setValue()` from code still works.
