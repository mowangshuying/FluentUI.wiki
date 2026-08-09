# FluLineEdit

> **Languages:** English | [简体中文](FluLineEdit-zh-CN)

## Overview

`FluLineEdit` is a single-line text input control that inherits from `QLineEdit`. It adds a WinUI 3-style focus indicator (an accent-colored bottom border drawn via `paintEvent`) and automatically switches its QSS stylesheet when the global theme changes.

It supports every standard `QLineEdit` feature — placeholder text, validators, echo modes, input masks — while applying Fluent Design visuals on top.

## Usage

### Basic usage

```cpp
#include "controls/FluLineEdit.h"

auto lineEdit = new FluLineEdit(this);
lineEdit->setFixedSize(240, 30);
lineEdit->setPlaceholderText(tr("Enter your name"));
```

### With validators

```cpp
auto intEdit = new FluLineEdit(this);
intEdit->setFixedWidth(200);
intEdit->setPlaceholderText(tr("Digits only"));
intEdit->setValidator(new QIntValidator(0, 100, intEdit));

// React to changes using the inherited QLineEdit signal
connect(intEdit, &QLineEdit::textChanged, this, [](const QString& text) {
    qDebug() << "Value:" << text;
});
```

### Reading the text

`FluLineEdit` inherits `QLineEdit` directly, so every standard accessor works:

```cpp
QString name = lineEdit->text();
lineEdit->setText("Hello");
lineEdit->clear();
lineEdit->setReadOnly(true);
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluLineEdit(QWidget* parent = nullptr)` | Constructs a line edit with Fluent styling. |

### Inherited from `QLineEdit`

`FluLineEdit` does not introduce new public methods. It exposes the full `QLineEdit` API, including:

| Method / Signal | Description |
|-----------------|-------------|
| `text()`, `setText()`, `clear()` | Get/set the current text. |
| `placeholderText()`, `setPlaceholderText()` | Hint text shown when empty. |
| `setReadOnly(bool)` | Disable user input while keeping selection active. |
| `setValidator(const QValidator*)` | Restrict input (e.g. `QIntValidator`, `QRegExpValidator`). |
| `setEchoMode(EchoMode)` | `Normal`, `Password`, `NoEcho`, `PasswordEchoOnEdit`. |
| `setMaxLength(int)` | Limit the number of characters. |
| `textChanged(const QString&)` | Signal emitted whenever the text changes. |
| `editingFinished()` | Signal emitted when Return/Enter is pressed or focus is lost. |
| `returnPressed()` | Signal emitted on Return/Enter. |

### Overrides

| Method | Purpose |
|--------|---------|
| `paintEvent(QPaintEvent*)` | Draws the accent-colored bottom indicator when the widget has focus. |

## Styling / QSS

`FluLineEdit.qss` is auto-loaded per theme via `FluStyleSheetUtils::setQssByFileName`. The QSS defines:

| Selector | Visual effect |
|----------|---------------|
| `FluLineEdit` | 4px rounded corners, 1px border with darker bottom edge, themed background. |
| `FluLineEdit:hover` | Slightly shifted background color. |
| `FluLineEdit:focus` | 2px accent-colored bottom border (handled by QSS + `paintEvent` indicator). |
| `FluLineEdit:disabled` | Faded text/border/background. |

The animated bottom-line indicator on focus is drawn programmatically by `FluStyleSheetUtils::drawBottomLineIndicator` inside `paintEvent`, not by QSS.

## Notes

- `FluLineEdit` is a thin wrapper over `QLineEdit`; prefer it over raw `QLineEdit` only when you need the Fluent theme integration. For plain-text use cases where Fluent styling is not required, `QLineEdit` alone is fine.
- The bottom border accent is drawn only when the widget has focus, matching WinUI 3's visual behavior.
- For an auto-suggest variant, see [`FluAutoSuggestBox`](FluAutoSuggestBox). For password input, see [`FluPasswordBox`](FluPasswordBox).
