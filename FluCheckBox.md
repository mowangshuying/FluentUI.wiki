# FluCheckBox

> **Languages:** English | [简体中文](FluCheckBox-zh-CN)

## Overview

`FluCheckBox` is a Fluent Design styled checkbox control. It inherits from `QCheckBox` and adds automatic theme-aware styling via QSS. CheckBox controls let the user select a combination of binary options. The indeterminate state can be used to indicate that an option is set for some, but not all, child options.

**Base class:** `QCheckBox`

**Header:** `#include "controls/FluCheckBox.h"`

## Usage

### Basic 2-state CheckBox

```cpp
#include "controls/FluCheckBox.h"

// Simple two-state checkbox with label
auto checkBox = new FluCheckBox("I accept the terms", this);
checkBox->move(50, 50);

// Connect to the toggled signal
connect(checkBox, &QCheckBox::toggled, this, [](bool checked) {
    qDebug() << "Checked:" << checked;
});
```

### 3-state CheckBox (indeterminate)

```cpp
#include "controls/FluCheckBox.h"

auto checkBox = new FluCheckBox("Select all items", this);
checkBox->setTristate(true);
checkBox->setCheckState(Qt::PartiallyChecked);

// Use stateChanged to handle all three states
connect(checkBox, &QCheckBox::stateChanged, this, [](int state) {
    switch (state) {
        case Qt::Unchecked:        qDebug() << "Unchecked"; break;
        case Qt::PartiallyChecked: qDebug() << "Indeterminate"; break;
        case Qt::Checked:          qDebug() << "Checked"; break;
    }
});
```

### Reacting to state changes

```cpp
auto checkBox = new FluCheckBox("Enable notifications", this);

connect(checkBox, &QCheckBox::stateChanged, this, [=](int state) {
    bool enabled = (state == Qt::Checked);
    // Apply the setting...
});
```

## API

Since `FluCheckBox` inherits from `QCheckBox`, all `QCheckBox` API is available. The class itself adds only:

### Constructors

| Method | Description |
|--------|-------------|
| `FluCheckBox(QWidget* parent = nullptr)` | Creates an empty checkbox. |
| `FluCheckBox(const QString& text, QWidget* parent = nullptr)` | Creates a checkbox with the given label text. |

### Inherited Key Methods (from QCheckBox)

| Method | Description |
|--------|-------------|
| `bool isChecked() const` | Returns whether the checkbox is checked. |
| `void setChecked(bool checked)` | Sets the checked state. |
| `bool isTristate() const` | Returns whether the checkbox is tri-state. |
| `void setTristate(bool tristate)` | Enables/disables the tri-state mode. |
| `Qt::CheckState checkState() const` | Returns the current check state. |
| `void setCheckState(Qt::CheckState state)` | Sets the check state. |
| `QString text() const` | Returns the label text. |
| `void setText(const QString& text)` | Sets the label text. |
| `bool isEnabled() const` | Returns whether the checkbox is enabled. |
| `void setEnabled(bool enabled)` | Enables or disables the checkbox. |

### Inherited Signals (from QCheckBox)

| Signal | Description |
|--------|-------------|
| `void stateChanged(int state)` | Emitted when the check state changes. |
| `void toggled(bool checked)` | Emitted when the checkbox is toggled. |
| `void clicked(bool checked)` | Emitted when the checkbox is clicked. |

### Theme Integration

`FluCheckBox` connects to `FluThemeUtils::themeChanged` at construction and automatically reloads its QSS (`FluCheckBox.qss`) whenever the application theme changes. No manual intervention is required.

## Styling / QSS

`FluCheckBox` is styled via the QSS file `FluCheckBox.qss`, available in three themes: `light`, `dark`, and `atomOneDark`.

Key QSS selectors and properties (light theme):

```css
/* Base sizing */
QCheckBox {
    min-height: 24px;
    max-height: 24px;
}

/* Indicator (the checkbox square) */
QCheckBox::indicator {
    width: 14px;
    height: 14px;
    border-radius: 3px;
    border: 1px solid rgb(133, 133, 133);
    background-color: rgb(237, 237, 237);
}

/* Checked state */
QCheckBox::indicator:checked {
    background-color: rgb(0, 90, 158);
    border: 1px solid rgb(0, 90, 158);
    image: url("../res/ControlResImages/CheckBox-White.png");
}

/* Indeterminate state */
QCheckBox::indicator:indeterminate {
    background-color: rgb(0, 90, 158);
    border: 1px solid rgb(0, 90, 158);
    image: url("../res/ControlResImages/CheckboxIndeterminate-White.png");
}

/* Disabled state */
QCheckBox::indicator:disabled {
    border: 1px solid rgb(187, 187, 187);
    background-color: rgb(200, 200, 200);
}
```

Supported pseudo-states: `:hover`, `:pressed`, `:checked`, `:pressed:checked`, `:indeterminate`, `:disabled`.

## Notes

- `FluCheckBox` is a thin wrapper around `QCheckBox` — it adds no new public API beyond the constructors. All standard `QCheckBox` functionality (tristate, check state, etc.) works as expected.
- The QSS file is loaded from the theme directory (e.g., `stylesheet/light/FluCheckBox.qss`) at construction and on every theme change.
- When using tri-state mode, prefer the `stateChanged(int)` signal over `toggled(bool)`, as the latter cannot distinguish between unchecked and indeterminate states.
- The accent color (`rgb(0, 90, 158)` in light theme) is defined in QSS and varies per theme.
- For selecting from mutually exclusive options, use `FluRadioButton` instead.
