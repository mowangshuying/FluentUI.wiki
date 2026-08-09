# FluToggleSwitch

> **Languages:** English | [简体中文](FluToggleSwitch-zh-CN)

## Overview

`FluToggleSwitch` is a custom-painted Fluent Design toggle switch control. It presents users with exactly two mutually exclusive options (like on/off), where choosing an option results in an immediate commit. The control features smooth knob animation, configurable text labels, multiple size variants, and full theme support.

**Base class:** `FluWidget`

**Header:** `#include "controls/FluToggleSwitch.h"`

## Usage

### Basic toggle switch

```cpp
#include "controls/FluToggleSwitch.h"

// Simple toggle switch with default settings
auto toggleSwitch = new FluToggleSwitch(this);
toggleSwitch->move(50, 50);

// Connect to the checkedChanged signal
connect(toggleSwitch, &FluToggleSwitch::checkedChanged, this, [](bool checked) {
    qDebug() << "Switch is" << (checked ? "ON" : "OFF");
});
```

### Toggle switch with label text

```cpp
auto sw = new FluToggleSwitch("Wi-Fi", this);
sw->move(50, 50);

// The text displayed next to the switch can be changed at any time
sw->setText("Bluetooth");
```

### On/Off state text

```cpp
auto sw = new FluToggleSwitch(this);
sw->setOnOffText("On", "Off");
sw->move(50, 50);

// The displayed text automatically changes based on the checked state:
// when ON → shows "On", when OFF → shows "Off"
```

### Toggle switch without text

```cpp
// Create a switch with no text label (just the track and knob)
auto sw = new FluToggleSwitch(this);
sw->setEmptyText(true);
sw->move(50, 50);
```

### Text on the left side

```cpp
auto sw = new FluToggleSwitch("Notifications", this);
sw->setTextPosition(TextPosition::Left);
sw->move(50, 50);
```

### Size variants

```cpp
// Normal size (full size, scale factor 1.0)
auto swNormal = new FluToggleSwitch("Normal", this);
swNormal->setSize(SwitchSize::Normal);
swNormal->move(50, 50);

// Medium size (0.8x scale, default)
auto swMedium = new FluToggleSwitch("Medium", this);
swMedium->setSize(SwitchSize::Medium);
swMedium->move(50, 100);

// Small size (0.6x scale, text is omitted for legibility)
auto swSmall = new FluToggleSwitch;
swSmall->setSize(SwitchSize::Small);
swSmall->move(50, 150);
```

### Custom colors

```cpp
auto sw = new FluToggleSwitch("Airplane Mode", this);
sw->setFillColorOn(QColor(0, 120, 212));   // Track color when ON
sw->setFillColor(QColor(237, 237, 237));    // Track color when OFF
sw->setBorderColor(QColor(130, 130, 130));  // Border color when OFF
sw->setKnobColor(QColor(255, 255, 255));    // Knob color
```

### Programmatic control

```cpp
auto sw = new FluToggleSwitch(this);

sw->setChecked(true);     // Turn ON
sw->setChecked(false);    // Turn OFF
sw->toggle();             // Toggle current state

bool isOn = sw->isChecked();
```

## API

### Enums

| Enum | Values | Description |
|------|--------|-------------|
| `TextPosition` | `Left`, `Right` | Position of the text label relative to the switch track. Default: `Right`. |
| `SwitchSize` | `Normal`, `Medium`, `Small` | Size variant. Normal = 1.0x (44×22), Medium = 0.8x, Small = 0.6x. Default: `Medium`. |

### Q_PROPERTY

| Property | Type | Description |
|----------|------|-------------|
| `checked` | `bool` | Whether the switch is in the ON state. |
| `text` | `QString` | Current display text. |
| `onText` | `QString` | Text shown when checked (ON). |
| `offText` | `QString` | Text shown when unchecked (OFF). |
| `borderColor` | `QColor` | Track border color (OFF state). |
| `fillColor` | `QColor` | Track fill color (OFF state). |
| `fillColorOn` | `QColor` | Track fill color (ON state). |
| `knobColor` | `QColor` | Knob (circle) color. |
| `textColor` | `QColor` | Label text color. |

### Constructors

| Method | Description |
|--------|-------------|
| `FluToggleSwitch(QWidget* parent = nullptr)` | Creates a toggle switch with default settings. |
| `FluToggleSwitch(const QString& text, QWidget* parent = nullptr)` | Creates a toggle switch with the given label text. |

### State Methods

| Method | Description |
|--------|-------------|
| `bool isChecked() const` | Returns whether the switch is ON. |
| `void setChecked(bool checked)` | Sets the switch state. Animates the knob. |
| `void toggle()` | Toggles the current state. |

### Text Methods

| Method | Description |
|--------|-------------|
| `QString getText() const` | Returns the current display text. |
| `void setText(const QString& text)` | Sets the display text. |
| `QString getOnText() const` | Returns the ON-state text. |
| `void setOnText(const QString& text)` | Sets the ON-state text. |
| `QString getOffText() const` | Returns the OFF-state text. |
| `void setOffText(const QString& text)` | Sets the OFF-state text. |
| `void setOnOffText(const QString& onText, const QString& offText)` | Sets both ON and OFF text at once. Also disables emptyText mode. |
| `bool isEmptyText() const` | Returns whether the switch shows no text. |
| `void setEmptyText(bool empty)` | If true, no text is displayed regardless of onText/offText. |

### Layout Methods

| Method | Description |
|--------|-------------|
| `TextPosition getTextPosition() const` | Returns the text position (Left or Right). |
| `void setTextPosition(TextPosition pos)` | Sets the text position. |

### Size Methods

| Method | Description |
|--------|-------------|
| `SwitchSize getSize() const` | Returns the current size variant. |
| `void setSize(SwitchSize size)` | Sets the size variant. Recalculates all metrics. |

### Color Methods

| Method | Description |
|--------|-------------|
| `QColor getBorderColor() const` / `void setBorderColor(QColor)` | Track border color (OFF). |
| `QColor getFillColor() const` / `void setFillColor(QColor)` | Track fill color (OFF). |
| `QColor getFillColorOn() const` / `void setFillColorOn(QColor)` | Track fill color (ON). |
| `QColor getKnobColor() const` / `void setKnobColor(QColor)` | Knob color. |
| `QColor getTextColor() const` / `void setTextColor(QColor)` | Label text color. |

### Animation Property

| Method | Description |
|--------|-------------|
| `qreal getKnobX() const` / `void setKnobX(qreal x)` | Knob horizontal position (used by QPropertyAnimation). |

### Signals

| Signal | Description |
|--------|-------------|
| `void checkedChanged(bool checked)` | Emitted when the checked state changes. |
| `void toggled(bool checked)` | Emitted when the switch is toggled. |

## Styling / QSS

`FluToggleSwitch` uses both QSS and custom painting. The QSS file `FluToggleSwitch.qss` sets the color properties via `qproperty-` declarations:

```css
/* light theme */
FluToggleSwitch {
    qproperty-borderColor: rgb(130, 130, 130);
    qproperty-fillColor: rgb(237, 237, 237);
    qproperty-fillColorOn: rgb(0, 90, 158);
    qproperty-knobColor: rgb(255, 255, 255);
    qproperty-textColor: rgb(0, 0, 0);
}
```

The track, knob, and shadow are rendered via `QPainter` in `paintEvent`, using these colors. Key visual features:

- **Track:** Rounded rectangle with interpolated fill color (transitions from OFF to ON color as the knob animates).
- **Knob:** Anti-aliased circle with drop shadow. On hover, the radius increases by 1px.
- **Border:** Thin border (0.7px for Normal/Medium, 0.5px for Small).
- **Disabled state:** 40% opacity applied to the entire painting.

## Notes

- `FluToggleSwitch` uses custom painting (not QSS styling of standard Qt controls), giving it full control over the visual appearance.
- The knob animates using `QPropertyAnimation` with 150ms duration and `OutCubic` easing curve.
- **Size behavior:** The control uses `setFixedSize(sizeHint())` — changing text, size variant, or text position will automatically resize the widget.
- **Small size text:** When `SwitchSize::Small` is active, text is omitted from rendering even if set, for legibility.
- **Keyboard support:** Space, Return, and Enter keys toggle the switch when focused.
- **`setOnOffText`** disables `emptyText` mode automatically. To go back to no-text mode, call `setEmptyText(true)`.
- Default size is `SwitchSize::Medium` (0.8x scale factor).
- The `backward compatibility alias` `getChecked()` is equivalent to `isChecked()`.
