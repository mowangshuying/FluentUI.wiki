# FluRepeatButton

> **Languages:** English | [简体中文](FluRepeatButton-zh-CN)

## Overview

`FluRepeatButton` is a Fluent Design repeat button that inherits from `QPushButton`. Similar to a standard button, the `clicked` event fires continuously while the user presses and holds the button, making it suitable for incremental controls (e.g., volume up/down, scroll, numeric stepper).

Key features:

- Built-in click counter: tracks the total number of clicks via an internal `m_clickedCount`.
- `clickedCountChanged(int)` signal emitted when the count is explicitly set via `setClickCount()`.
- Automatic theme-aware QSS loading.

Default fixed size is **200 × 30 px**.

## Usage

### Basic repeat button

```cpp
#include "controls/FluRepeatButton.h"

auto repeatBtn = new FluRepeatButton(this);
repeatBtn->setFixedSize(120, 30);
repeatBtn->setText("Click and hold");
```

### Track total clicks

```cpp
auto repeatBtn = new FluRepeatButton(this);
repeatBtn->setText("+1");

// The internal clickedCount increments on each clicked signal.
// Use getClickCount() to read the current count.
connect(repeatBtn, &QPushButton::clicked, this, [=]() {
    qDebug() << "Total clicks:" << repeatBtn->getClickCount();
});
```

### Set click count programmatically

```cpp
repeatBtn->setClickCount(0);  // Reset counter
// The clickedCountChanged signal will be emitted
```

### Respond to count changes

```cpp
auto repeatBtn = new FluRepeatButton(this);
repeatBtn->setText("Increment");

auto* label = new QLabel("Count: 0", this);
connect(repeatBtn, &FluRepeatButton::clickedCountChanged, this, [=](int count) {
    label->setText(QString("Count: %1").arg(count));
});
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluRepeatButton(QWidget *parent = nullptr)` | Creates a repeat button with click count initialized to 0 (200 × 30 px). |

### Methods

| Method | Description |
|---|---|
| `void setClickCount(int count)` | Sets the click count and emits `clickedCountChanged(int)`. |
| `int getClickCount()` | Returns the current accumulated click count. |

### Signals

| Signal | Description |
|---|---|
| `void clickedCountChanged(int clickCount)` | Emitted when `setClickCount()` is called with a new value. |
| `void clicked(bool checked = false)` | Inherited from `QPushButton`. Emitted on each click (fires continuously when held). |

### Public Slots

| Slot | Description |
|---|---|
| `void onThemeChanged()` | Reloads QSS on theme change. |

### Internal Behavior

On each `clicked` signal, the constructor's internal lambda `m_clickedCount++` increments the counter:

```cpp
connect(this, &FluRepeatButton::clicked, [=](bool) { m_clickedCount++; });
```

This counter is internal and **does not emit** `clickedCountChanged` automatically. The signal is only emitted when `setClickCount()` is called explicitly.

## Styling / QSS

`FluRepeatButton` loads `FluRepeatButton.qss` on construction and on theme change. The QSS file lives in `stylesheet/{light,dark,atomOneDark}/FluRepeatButton.qss`.

The QSS follows the same pattern as `FluPushButton` with standard states:

| State | Selector |
|---|---|
| Normal | `FluRepeatButton { ... }` |
| Hover | `FluRepeatButton:hover { ... }` |
| Pressed | `FluRepeatButton:pressed { ... }` |
| Disabled | `FluRepeatButton:disabled { ... }` |

## Notes

- `FluRepeatButton` inherits from `QPushButton`. The "repeat" behavior (continuous click firing while held) relies on QPushButton's `autoRepeat` property. By default, `autoRepeat` is `false` in Qt — you may need to call `repeatBtn->setAutoRepeat(true)` to enable true repeat behavior, along with `setAutoRepeatInterval()` and `setAutoRepeatDelay()` to control the timing.
- The `m_clickedCount` increments silently on every click. It does not automatically emit `clickedCountChanged`; use `setClickCount()` to trigger the signal.
- `getClickCount()` returns a plain `int` (not `const`). The counter can be reset via `setClickCount(0)`.
- Default constructor size is 200 × 30 px. Call `setFixedSize()` to override.
- The control name "RepeatButton" aligns with the WinUI 3 / UWP control of the same name. For true WinUI-compatible repeat behavior, ensure `autoRepeat` is enabled.
