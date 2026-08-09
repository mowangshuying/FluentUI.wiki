# FluToolTip

> **Languages:** English | [简体中文](FluToolTip-zh-CN)

## Overview

`FluToolTip` is a lightweight floating tooltip widget that displays short descriptive text when the user hovers over a target control. It follows the WinUI 3 tooltip design: rounded corners, semi-transparent background, fade-in / fade-out animations, and automatic screen-edge clamping.

**Base class:** `QWidget`
**Header:** `#include "controls/FluToolTip.h"`

Key characteristics:
- Uses `Qt::ToolTip` window flag (always-on-top, non-activating, translucent background).
- Appears after a **1 000 ms** hover delay.
- Auto-hides after **5 000 ms**.
- Fade animation duration: **167 ms** (OutCubic easing).
- Maximum width: **320 px**; text wraps via `Qt::TextWordWrap`.
- Automatically repositions to stay within the available screen area.

## Usage

### Basic single-line tooltip

```cpp
#include "controls/FluToolTip.h"
#include "controls/FluPushButton.h"

auto btn = new FluPushButton(tr("Hover me"), parentWidget);
btn->move(50, 30);

// Static factory: parent, target, text, placement (default = Bottom)
FluToolTip::setToolTip(parentWidget, btn, "This is a tooltip.");
```

### Multi-line tooltip

```cpp
auto btn = new FluPushButton(tr("Hover for details"), parentWidget);
btn->move(50, 30);

FluToolTip::setToolTip(parentWidget, btn,
                       "This tooltip spans multiple lines\n"
                       "to show how longer descriptions\n"
                       "are displayed gracefully.");
```

### Specifying placement

```cpp
auto topBtn   = new FluPushButton(tr("Top"),   parentWidget);
auto leftBtn  = new FluPushButton(tr("Left"),  parentWidget);
auto rightBtn = new FluPushButton(tr("Right"), parentWidget);

FluToolTip::setToolTip(parentWidget, topBtn,   "Above the button",  FluToolTip::Placement::Top);
FluToolTip::setToolTip(parentWidget, leftBtn,  "To the left",       FluToolTip::Placement::Left);
FluToolTip::setToolTip(parentWidget, rightBtn, "To the right",      FluToolTip::Placement::Right);
```

### Changing placement at runtime

```cpp
FluToolTip* tip = FluToolTip::setToolTip(parentWidget, btn, "Dynamic tip");
// Later…
tip->setPlacement(FluToolTip::Placement::Top);
tip->setText("Updated text");
```

### Programmatic show / hide

```cpp
FluToolTip* tip = FluToolTip::setToolTip(parentWidget, btn, "Manual control");
tip->showToolTip();   // show immediately (bypasses hover delay)
tip->hideToolTip();   // fade out and hide
```

## API

### Enum — `FluToolTip::Placement`

| Value | Description |
|---|---|
| `Top` | Centered above the target |
| `TopLeft` | Above and to the left of the target |
| `TopRight` | Above and to the right of the target |
| `Bottom` | Centered below the target (**default**) |
| `BottomLeft` | Below and to the left of the target |
| `BottomRight` | Below and to the right of the target |
| `Left` | Vertically centered, to the left |
| `Right` | Vertically centered, to the right |

### Static Methods

| Signature | Description |
|---|---|
| `static FluToolTip* setToolTip(QWidget* parent, QWidget* target, const QString& text, Placement placement = Placement::Bottom)` | Factory that creates a tooltip attached to *target*. Returns the created instance (owned by *parent*'s object tree). Returns `nullptr` if *parent* or *target* is `nullptr`. |

### Public Methods

| Method | Description |
|---|---|
| `void setText(const QString& text)` | Set the tooltip text. Automatically adjusts size and repositions. |
| `QString getText() const` | Get the current tooltip text. |
| `void setPlacement(Placement placement)` | Change the display position relative to the target. |
| `Placement getPlacement() const` | Get the current placement. |
| `void showToolTip()` | Show the tooltip immediately with fade-in animation. |
| `void hideToolTip()` | Fade out and hide the tooltip. |
| `void setOpacity(double opacity)` | Set the opacity (used internally by the fade animation). |
| `double getOpacity() const` | Get the current opacity. |

### Qt Properties

| Property | Type | Description |
|---|---|---|
| `opacity` | `double` | Drives the fade-in/fade-out animation via `QPropertyAnimation`. |

## Styling / QSS

`FluToolTip` loads `FluToolTip.qss` on construction and whenever the theme changes.

**Light theme:**
```css
FluToolTip {
    background-color: #F7F7F7;
    color: rgba(0, 0, 0, 226);
    border: 1px solid rgba(0, 0, 0, 40);
    border-radius: 4px;
    font-size: 12px;
    padding: 6px 9px 8px 9px;
}
```

**Dark theme:**
```css
FluToolTip {
    background-color: #2C2C2C;
    color: #FFFFFF;
    border: 1px solid rgba(0, 0, 0, 51);
    border-radius: 4px;
    font-size: 12px;
    padding: 6px 9px 8px 9px;
}
```

**AtomOneDark theme:**
```css
FluToolTip {
    background-color: #252525;
    color: #E0E0E0;
    border: 1px solid rgb(71, 74, 79);
    border-radius: 4px;
    font-size: 12px;
    padding: 6px 9px 8px 9px;
}
```

Customize by overriding the QSS file or by calling `FluStyleSheetUtils::setQssByFileName()` with a custom path.

## Notes

1. **Lifetime** — The tooltip is owned by the *parent* widget's Qt object tree. Do **not** `delete` it manually. When the *target* widget is destroyed, the tooltip clears its reference automatically.
2. **Event filter** — `FluToolTip` installs an event filter on the target to detect `HoverEnter`, `HoverLeave`, `MouseButtonPress`, `Hide`, `Resize`, and `Move` events. The filter is removed automatically in the destructor.
3. **Screen-edge clamping** — If the default bottom placement would overflow the available screen area, the tooltip flips above the target. Horizontal position is clamped to the screen bounds in all cases.
4. **Maximum width** — The tooltip caps at 320 px. Longer text is word-wrapped automatically.
5. **Mouse click dismisses** — Pressing any mouse button on the target immediately hides the tooltip.
6. **No signals** — `FluToolTip` does not emit signals. Interaction is driven entirely by the event filter on the target widget.
