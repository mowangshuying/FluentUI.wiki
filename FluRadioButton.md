# FluRadioButton

> **Languages:** English | [简体中文](FluRadioButton-zh-CN)

## Overview

`FluRadioButton` is a Fluent Design styled radio button control. It inherits from `QRadioButton` and adds automatic theme-aware styling via QSS. Use RadioButton to let a user choose between mutually exclusive, related options. Generally contained within a `FluVRadioGroupBox` or `FluHRadioGroupBox` group control.

**Base class:** `QRadioButton`

**Header:** `#include "controls/FluRadioButton.h"`

## Usage

### Basic radio button group (vertical)

```cpp
#include "controls/FluRadioButton.h"
#include "controls/FluVRadioGroupBox.h"

// Create a vertical radio group box
auto* groupBox = new FluVRadioGroupBox("Options", this);
groupBox->move(50, 50);

auto btn1 = new FluRadioButton("Option 1", groupBox);
auto btn2 = new FluRadioButton("Option 2", groupBox);
auto btn3 = new FluRadioButton("Option 3", groupBox);

groupBox->addRadioButton(btn1);
groupBox->addRadioButton(btn2);
groupBox->addRadioButton(btn3);
```

### Horizontal radio button group

```cpp
#include "controls/FluRadioButton.h"
#include "controls/FluHRadioGroupBox.h"

auto* hGroup = new FluHRadioGroupBox("Background", this);

auto btn1 = new FluRadioButton("Green", hGroup);
auto btn2 = new FluRadioButton("Yellow", hGroup);
auto btn3 = new FluRadioButton("White", hGroup);

hGroup->addRadioButton(btn1);
hGroup->addRadioButton(btn2);
hGroup->addRadioButton(btn3);
```

### Reacting to selection changes

```cpp
auto* group = new FluHRadioGroupBox("Border");
auto btn1 = new FluRadioButton("Green", group);
auto btn2 = new FluRadioButton("Yellow", group);
auto btn3 = new FluRadioButton("White", group);
group->addRadioButton(btn1);
group->addRadioButton(btn2);
group->addRadioButton(btn3);

connect(btn1, &FluRadioButton::toggled, [=]() { /* apply green border */ });
connect(btn2, &FluRadioButton::toggled, [=]() { /* apply yellow border */ });
connect(btn3, &FluRadioButton::toggled, [=]() { /* apply white border */ });
```

### Using with QButtonGroup (manual grouping)

```cpp
#include <QButtonGroup>

auto* buttonGroup = new QButtonGroup(this);
auto btn1 = new FluRadioButton("Small", this);
auto btn2 = new FluRadioButton("Medium", this);
auto btn3 = new FluRadioButton("Large", this);

buttonGroup->addButton(btn1);
buttonGroup->addButton(btn2);
buttonGroup->addButton(btn3);

btn1->move(50, 50);
btn2->move(50, 80);
btn3->move(50, 110);
```

## API

Since `FluRadioButton` inherits from `QRadioButton`, all `QRadioButton` / `QAbstractButton` API is available. The class itself adds only:

### Constructors

| Method | Description |
|--------|-------------|
| `FluRadioButton(QWidget* parent = nullptr)` | Creates an empty radio button. |
| `FluRadioButton(const QString& text, QWidget* parent = nullptr)` | Creates a radio button with the given label text. |

### Public Slots

| Slot | Description |
|------|-------------|
| `void onThemeChanged()` | Reloads QSS when the application theme changes. Called automatically via signal connection. |

### Inherited Key Methods (from QRadioButton / QAbstractButton)

| Method | Description |
|--------|-------------|
| `bool isChecked() const` | Returns whether the radio button is selected. |
| `void setChecked(bool checked)` | Sets the checked state (selects the button). |
| `QString text() const` | Returns the label text. |
| `void setText(const QString& text)` | Sets the label text. |
| `bool isEnabled() const` | Returns whether the button is enabled. |
| `void setEnabled(bool enabled)` | Enables or disables the button. |

### Inherited Signals (from QAbstractButton)

| Signal | Description |
|--------|-------------|
| `void toggled(bool checked)` | Emitted when the radio button is toggled. |
| `void clicked(bool checked)` | Emitted when the button is clicked. |
| `void pressed()` | Emitted when the button is pressed. |
| `void released()` | Emitted when the button is released. |

### Helper Classes: Radio Group Boxes

FluentUI provides two group box helpers for arranging radio buttons:

- **`FluVRadioGroupBox`** — Arranges radio buttons vertically. Inherits `QGroupBox`.
- **`FluHRadioGroupBox`** — Arranges radio buttons horizontally. Inherits `QGroupBox`.

Both provide:

| Method | Description |
|--------|-------------|
| `FluVRadioGroupBox(QWidget* parent)` / `FluHRadioGroupBox(QWidget* parent)` | Creates an untitled group box. |
| `FluVRadioGroupBox(QString title, QWidget* parent)` / `FluHRadioGroupBox(QString title, QWidget* parent)` | Creates a titled group box. |
| `void addRadioButton(FluRadioButton* radioButton)` | Adds a radio button to the group (enables exclusive selection). |

## Styling / QSS

`FluRadioButton` is styled via the QSS file `FluRadioButton.qss`, available in three themes.

Key QSS selectors and properties (light theme):

```css
/* Base sizing */
QRadioButton {
    min-height: 22px;
    max-height: 22px;
}

/* Indicator (the circle) */
QRadioButton::indicator {
    width: 16px;
    height: 16px;
    border-radius: 9px;
    border: 1px solid rgb(138, 138, 138);
    background-color: rgb(237, 237, 237);
}

/* Checked state */
QRadioButton::indicator:checked {
    background-color: rgb(0, 90, 158);
    border: 1px solid rgb(0, 90, 158);
    image: url("../res/ControlResImages/RadioButton-White.png");
}

/* Disabled state */
QRadioButton:disabled {
    color: rgb(157, 157, 157);
}

QRadioButton::indicator:disabled {
    border: 1px solid rgb(229, 229, 229);
    background-color: rgb(245, 245, 245);
}
```

Supported pseudo-states: `:hover`, `:pressed`, `:checked`, `:checked:hover`, `:checked:pressed`, `:disabled`.

## Notes

- `FluRadioButton` is a thin wrapper around `QRadioButton` — the main addition is automatic QSS theme support.
- **Mutual exclusivity:** Radio buttons are automatically exclusive when placed inside a `FluVRadioGroupBox` or `FluHRadioGroupBox` (they use an internal `QButtonGroup`). You can also use a plain `QButtonGroup` for custom layouts.
- Use `FluVRadioGroupBox` for vertical layouts and `FluHRadioGroupBox` for horizontal layouts.
- To detect which option was selected, connect to the `toggled(bool)` signal of each radio button, or connect to `QButtonGroup::buttonClicked(QAbstractButton*)`.
- For selecting multiple independent options, use `FluCheckBox` instead.
- The `onThemeChanged()` slot is public, allowing manual invocation if needed.
