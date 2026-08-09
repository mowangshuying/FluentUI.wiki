# FluPushButton

> **Languages:** English | [简体中文](FluPushButton-zh-CN)

## Overview

`FluPushButton` is the standard Fluent Design push button. It inherits directly from `QPushButton` and adds:

- Automatic theme-aware QSS loading (`FluPushButton.qss` for Light / Dark / AtomOneDark).
- A `pill` boolean property that switches between the default 4 px rounded-rectangle style and a fully-rounded "pill" shape via the QSS property selector `[pill=true]`.
- Automatic reaction to `FluThemeUtils::themeChanged`.

Default fixed size is **200 × 30 px** (set in the constructor; can be overridden with `setFixedSize()`).

## Usage

### Basic button with text

```cpp
#include "controls/FluPushButton.h"

auto btn = new FluPushButton(this);
btn->setText("Standard XAML button");
```

### Constructor with text

```cpp
auto btn = new FluPushButton("Click Me", this);
```

### Pill (fully-rounded) variant

```cpp
auto btn = new FluPushButton("Pill Button", this);
btn->setPill(true);
```

### Connecting to the clicked signal (inherited from QPushButton)

```cpp
auto btn = new FluPushButton("Save", this);
connect(btn, &FluPushButton::clicked, this, []() {
    qDebug() << "Button clicked!";
});
```

### Disable the button

```cpp
btn->setEnabled(false);
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluPushButton(QWidget *parent = nullptr)` | Creates a default button (200 × 30 px). |
| `FluPushButton(const QString &text, QWidget *parent = nullptr)` | Creates a button with the given text. |

### Properties

| Property | Type | Access | Description |
|---|---|---|---|
| `pill` | `bool` | `getPill()` / `setPill(bool)` | When `true`, the button uses a fully-rounded pill shape. Default: `false`. |

### Signals (inherited from QPushButton)

| Signal | Description |
|---|---|
| `clicked(bool checked = false)` | Emitted when the button is clicked. |
| `pressed()` | Emitted when the button is pressed. |
| `released()` | Emitted when the button is released. |
| `toggled(bool checked)` | Emitted when a checkable button changes state. |

### Inherited Methods (commonly used)

| Method | Description |
|---|---|
| `setText(const QString &text)` | Sets the button label text. |
| `setEnabled(bool enabled)` | Enables or disables the button. |
| `setFixedSize(int w, int h)` | Overrides the default 200 × 30 size. |
| `setIcon(const QIcon &icon)` | Sets an icon on the button. |
| `setCheckable(bool checkable)` | Makes the button checkable. |

### Internal Slot

| Slot | Description |
|---|---|
| `onThemeChanged()` | Called automatically when `FluThemeUtils::themeChanged` is emitted; reloads QSS. |

## Styling / QSS

`FluPushButton` loads `FluPushButton.qss` automatically on construction and whenever the theme changes. The QSS file lives in `stylesheet/{light,dark,atomOneDark}/FluPushButton.qss`.

Key QSS states:

| State | Selector |
|---|---|
| Normal | `FluPushButton { ... }` |
| Pill shape | `FluPushButton[pill=true] { border-radius: 15px; }` |
| Hover | `FluPushButton:hover { ... }` |
| Pressed | `FluPushButton:pressed { ... }` |
| Disabled | `FluPushButton:disabled { ... }` |

Theme switching is handled by `FluThemeUtils::setTheme(FluTheme)`, which emits `themeChanged(FluTheme)`. The button connects to this signal in its constructor and reloads the appropriate QSS file.

## Notes

- The default fixed size (200 × 30) is set in the constructor. Call `setFixedSize()` after construction to override.
- `FluPushButton` inherits from `QPushButton`, so all standard Qt button features (checkable, auto-default, shortcuts, etc.) work as expected.
- Do not manually call `onThemeChanged()`; it is connected to the global theme signal automatically.
- If you need an accent-colored button, use `FluStyleButton` instead (demonstrated in the Gallery as a separate control).
- If you need a button with a graphical (pixmap) icon, use `FluGraphicalButton`.
- The `pill` property triggers a QSS property selector change; the style engine calls `style()->polish()` to refresh automatically.
