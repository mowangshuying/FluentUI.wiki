# FluToggleButton

> **Languages:** English | [简体中文](FluToggleButton-zh-CN)

## Overview

`FluToggleButton` is a Fluent Design toggle (on/off) button that inherits from `QPushButton`. Unlike `QPushButton`'s built-in `checkable` mechanism, `FluToggleButton` implements its own `toggled` state managed through a custom QSS property selector `[toggled=true/false]`, which drives entirely different visual styles for each state (accent-colored when toggled on, standard when off).

Key features:

- Custom `toggled` property with QSS property selector for distinct on/off visuals.
- `toggledChanged(bool)` signal emitted on every state transition.
- Automatic theme-aware QSS loading.
- Toggled-on state uses the Windows accent color (blue by default) with white text; toggled-off state uses the standard neutral button style.

Default fixed size is **120 × 30 px**.

## Usage

### Basic toggle button

```cpp
#include "controls/FluToggleButton.h"

auto btn = new FluToggleButton(this);
btn->setText("Toggle Button");
```

### Set initial state

```cpp
auto btn = new FluToggleButton(this);
btn->setText("Checked");
btn->setToggled(true);
```

### Listen for state changes

```cpp
auto btn = new FluToggleButton(this);
btn->setText("Toggle Me");

auto label = new QLabel("State: Unchecked", this);
connect(btn, &FluToggleButton::toggledChanged, this, [=](bool isToggled) {
    label->setText(isToggled ? "State: Checked" : "State: Unchecked");
});
```

### Disabled toggle button (preserves toggled appearance)

```cpp
auto btn = new FluToggleButton(this);
btn->setText("Checked & Disabled");
btn->setToggled(true);
btn->setEnabled(false);
```

## API

### Constructors

| Signature | Description |
|---|---|
| `explicit FluToggleButton(QWidget *parent = nullptr)` | Creates a toggle button in the untoggled state (120 × 30 px). |

### Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `toggled` | `bool` | `getToggled()` / `setToggled(bool)` | Current toggle state. Also exposed as Q_OBJECT property `toggled`. |

### Methods

| Method | Description |
|---|---|
| `bool getToggled() const` | Returns the current toggle state (`true` = toggled on). |
| `void setToggled(bool isToggled)` | Sets the toggle state. If unchanged, returns immediately. Otherwise updates the QSS property, repaints, and emits `toggledChanged`. |

### Signals

| Signal | Description |
|---|---|
| `void toggledChanged(bool isToggled)` | Emitted when the toggle state changes. |

### Public Slots

| Slot | Description |
|---|---|
| `void onToggled()` | Connected internally to `clicked()`; flips the toggle state. |
| `void onThemeChanged()` | Reloads QSS on theme change. |

### Inherited Methods (from QPushButton, commonly used)

| Method | Description |
|---|---|
| `setText(const QString &)` | Sets the button label. |
| `setEnabled(bool)` | Enables or disables the button; disabled state has its own QSS style. |

## Styling / QSS

`FluToggleButton` loads `FluToggleButton.qss` on construction and on theme change. The QSS file lives in `stylesheet/{light,dark,atomOneDark}/FluToggleButton.qss`.

The QSS uses the custom property `[toggled=false]` and `[toggled=true]` to apply completely different styles:

| State | Selector | Visual |
|---|---|---|
| Off | `FluToggleButton[toggled=false]` | Neutral background, dark text |
| On | `FluToggleButton[toggled=true]` | Accent (blue) background, white text |
| Off hover | `FluToggleButton[toggled=false]:hover` | Slightly darker neutral background |
| On hover | `FluToggleButton[toggled=true]:hover` | Slightly lighter accent background |
| Off pressed | `FluToggleButton[toggled=false]:pressed` | Flattened neutral background |
| On pressed | `FluToggleButton[toggled=true]:pressed` | Accent background, no bottom border |
| Disabled | `FluToggleButton:disabled` | Dimmed text, faded background |
| On + Disabled | `FluToggleButton[toggled=true]:disabled` | Faded accent background |

`setToggled()` calls `setProperty("toggled", ...)` followed by `style()->polish(this)` to force the QSS engine to re-evaluate the property selector.

## Notes

- `FluToggleButton` does **not** use `QPushButton::setCheckable(true)`. It manages its own `toggled` state independently.
- The `clicked` signal (inherited from `QPushButton`) is connected to `onToggled()` in the constructor, which calls `setToggled(!m_isToggled)`.
- `setToggled()` has a guard: if the new value equals the current value, it returns without emitting the signal.
- The `toggled` property is registered via `Q_PROPERTY`, making it accessible in QML bindings if Python/QML bindings are built.
- Do not confuse `toggledChanged(bool)` with QPushButton's `toggled(bool)` — they are different signals. Use `toggledChanged` for `FluToggleButton`.
