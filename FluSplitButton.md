# FluSplitButton

> **Languages:** English | [简体中文](FluSplitButton-zh-CN)

## Overview

`FluSplitButton` is a Fluent Design split button — a two-part button where the left section acts as the primary action target and the right section is a drop-down trigger with a chevron-down icon. It inherits from `FluWidget` (not `QPushButton`).

The control is designed as a **composable building block**: the `clicked()` signal is emitted when either section is clicked, and the developer is responsible for providing the actual drop-down content (e.g., a `FluColorFlyout`, a `QMenu`, or any custom popup widget).

Key features:

- Two-section layout: text button + dropdown chevron button.
- `setText()` to set the label on the primary section.
- `setEnabled()` propagates to both internal buttons.
- Automatic theme-aware QSS loading and chevron icon refresh.

Default fixed height is **30 px**.

## Usage

### Basic split button with a color picker flyout

```cpp
#include "controls/FluSplitButton.h"
#include "controls/FluColorFlyout.h"
#include "controls/FluColorButton.h"

auto splitBtn = new FluSplitButton(this);
splitBtn->setText("Choose Color");
splitBtn->setFixedSize(130, 30);

connect(splitBtn, &FluSplitButton::clicked, this, [=]() {
    auto* flyout = new FluColorFlyout(splitBtn);
    flyout->setAttribute(Qt::WA_DeleteOnClose);

    flyout->addColorButton(new FluColorButton(QColor(255, 0, 0)), 0, 0);
    flyout->addColorButton(new FluColorButton(QColor(0, 128, 0)), 0, 1);
    flyout->addColorButton(new FluColorButton(QColor(0, 0, 255)), 0, 2);

    connect(flyout, &FluColorFlyout::colorChanged, this, [](QColor color) {
        qDebug() << "Selected color:" << color.name();
    });

    flyout->show();
});
```

### Simple text-only split button

```cpp
auto splitBtn = new FluSplitButton(this);
splitBtn->setText("Font Options");
splitBtn->setFixedSize(130, 30);

connect(splitBtn, &FluSplitButton::clicked, this, []() {
    qDebug() << "Split button clicked — show your popup here.";
});
```

### Disable the split button

```cpp
splitBtn->setEnabled(false);
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluSplitButton(QWidget *parent = nullptr)` | Creates a split button with an empty text area and a chevron-down icon button. |

### Methods

| Method | Description |
|---|---|
| `void setText(QString text)` | Sets the text on the primary (left) button section. |
| `void setEnabled(bool enabled)` | Enables/disables the control and both internal buttons. |

### Signals

| Signal | Description |
|---|---|
| `void clicked()` | Emitted when either the text button or the dropdown button is clicked. |

### Public Slots

| Slot | Description |
|---|---|
| `void onThemeChanged()` | Updates the chevron icon for the current theme and reloads QSS. |

### Protected Members

| Member | Type | Description |
|---|---|---|
| `m_mainLayout` | `QHBoxLayout*` | Internal layout holding the two buttons. |
| `m_dropDownButton` | `QPushButton*` | The right-side chevron-down button. |
| `m_textButton` | `QPushButton*` | The left-side text button. |

## Styling / QSS

`FluSplitButton` loads `FluSplitButton.qss` on construction and on theme change via `FluStyleSheetUtils::setQssByFileName()`. The QSS file lives in `stylesheet/{light,dark,atomOneDark}/FluSplitButton.qss`.

The internal buttons use `objectName` for QSS targeting:

| Widget | objectName | Role |
|---|---|---|
| Text button | `"textBtn"` | Primary action area |
| Dropdown button | `"dropDownBtn"` | Chevron trigger |

On theme change, `onThemeChanged()` refreshes the chevron-down icon using `FluIconUtils::getFluentIcon(FluAwesomeType::ChevronDown, theme)`.

## Notes

- `FluSplitButton` inherits from `FluWidget` (which is a `QWidget`), **not** from `QPushButton`.
- The split button does **not** include a built-in menu or popup. The developer must implement the drop-down behavior in response to the `clicked()` signal.
- Both the text button and dropdown button emit `clicked()` — there is no separate signal for "dropdown clicked" vs. "text clicked". If you need to distinguish them, access the internals differently.
- Unlike `FluDropDownButton`, which has a built-in `FluMenu`, `FluSplitButton` is a more flexible primitive.
- Use `setFixedSize()` to set both width and height; the control has no default width.
- The `FluColorFlyout` example in the Gallery is the canonical usage pattern for this control.
