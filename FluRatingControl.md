# FluRatingControl

> **Languages:** English | [简体中文](FluRatingControl-zh-CN)

## Overview

`FluRatingControl` is a 5-star rating control derived from `FluWidget`. It is drawn entirely with `QPainter` (no child widgets), aims to match the WinUI 3 `RatingControl`, and supports **half-star precision (0.5 steps)**, click-to-select, hover preview, programmatic value setting, and a `valueChanged` signal.

The control has a fixed size of 170×45 px.

## Usage

### Basic usage

```cpp
#include "controls/FluRatingControl.h"

auto rating = new FluRatingControl(this);
```

### Setting / reading the value

```cpp
rating->setValue(3.5);        // supports half stars (0.0, 0.5, 1.0, ... , 5.0)
double v = rating->getValue(); // 0.0 .. 5.0
```

### Reacting to changes

```cpp
connect(rating, &FluRatingControl::valueChanged, this, [](double v) {
    qDebug() << "Rating changed to" << v;
});
```

### Read-only display (e.g. average rating)

```cpp
rating->setReadOnly(true);   // disables hover preview and click editing
rating->setValue(4.5);
```

### Clearing on click

By default, clicking the currently-selected value clears the rating back to `0` (WinUI `IsClearEnabled` semantics):

```cpp
rating->setClearEnabled(true);   // default; click current value to clear
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluRatingControl(QWidget* parent = nullptr)` | Constructs the control (170×45, 5 stars, mouse tracking enabled). |

### Public methods

| Method | Description |
|--------|-------------|
| `double getValue() const` | Returns the current rating (0.0–5.0, snapped to 0.5 steps). |
| `void setValue(double value)` | Sets the rating. Clamped to `[0, MaxRating]` and snapped to 0.5; emits `valueChanged` when changed. |
| `bool isReadOnly() const` | Returns whether hover/click editing is disabled. |
| `void setReadOnly(bool readOnly)` | Enables/disables editing. |
| `bool isClearEnabled() const` | Returns whether clicking the current value clears it. |
| `void setClearEnabled(bool clearEnabled)` | Enables/disables clear-on-click. |

### Qt property

| Property | Type | Access | Notification |
|----------|------|--------|--------------|
| `value` | `double` | `getValue()` / `setValue(double)` | `valueChanged(double)` |

### Signals

| Signal | Description |
|--------|-------------|
| `valueChanged(double value)` | Emitted when the rating changes (including clearing to `0`). |

### Protected overrides

| Method | Description |
|--------|-------------|
| `paintEvent(QPaintEvent*)` | Draws the 5 stars with `QPainter`, using clipping for half-filled stars. |
| `mousePressEvent(QMouseEvent*)` | Sets the rating from the pointer position (or clears if cleared enabled). |
| `mouseMoveEvent(QMouseEvent*)` | Updates hover preview. |
| `leaveEvent(QEvent*)` | Clears hover preview. |

## Styling / QSS

`FluRatingControl` uses `FluRatingControl.qss` for the background/disabled opacity and paints the stars itself with theme-aware colors:

| Role | AtomOneDark | Dark | Light |
|------|-------------|------|-------|
| Accent (selected star) | rgb(82,139,255) | rgb(118,185,237) | rgb(0,90,158) |
| Empty star outline | rgb(120,124,130) | rgb(150,150,154) | rgb(169,169,174) |

## Notes

- **Half stars** are supported for both programmatic values and hover/click input (the pointer hits the left or right half of a star).
- **Clicking** the currently selected value clears it to `0` when `IsClearEnabled` is on (default).
- The star shape is a standard 5-point star `QPainterPath`; the solid portion is clipped to the current fraction for fractional values.
- The control is fixed at 170×45. Adjust `m_maxRating`, the star size and spacing in `starValueAt()`/`paintEvent()` for other layouts.