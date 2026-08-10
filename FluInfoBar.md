# FluInfoBar

> **Languages:** English | [简体中文](FluInfoBar-zh-CN)

## Overview

`FluInfoBar` is a WinUI 3–style information banner that supports two forms: a **persistent** (inline) banner that can be embedded into a layout and remains visible, and a **toast** that appears and automatically disappears after a duration. It shows an icon, an optional title, a message, and an optional close button.

**Base class:** `FluWidget`
**Header:** `#include "controls/FluInfoBar.h"`

Key characteristics:
- **Severity levels:** `Informational`, `Success`, `Warning`, `Error` — each drives the icon, accent color, and themed QSS.
- **Persistent / inline mode:** add the bar to a layout; it stays open (fade in) until closed.
- **Toast mode:** via `FluInfoBarMgr` (or directly) the bar auto-disappears after a configurable duration.
- **Open/close animation:** fade-in on open (~200 ms OutCubic), fade-out on close (~250 ms).
- **Left 4px accent stripe:** self-drawn in `paintEvent`, clipped to the rounded background, colored by severity and theme.
- **Theme-aware:** loads `FluInfoBar.qss` for Light / Dark / AtomOneDark themes; reloads on `onThemeChanged()`.
- Close button emits `closeRequested()` and hides the bar.

## Usage

### Persistent (inline) banner embedded in a layout

```cpp
#include "controls/FluInfoBar.h"

auto infoBar = new FluInfoBar(FluInfoBarSeverity::Informational, parentWidget);
infoBar->setTitle("Information");
infoBar->setMessage("This is an informational message.");
infoBar->setIsOpen(true);
infoBar->setIsClosable(true);
layout->addWidget(infoBar);
```

### Toast (auto-disappear) via FluInfoBarMgr

```cpp
#include "controls/FluInfoBarMgr.h"

// Top-center (default) toast.
FluInfoBarMgr::showInfoBar(window(), FluInfoBarSeverity::Success, "Operation completed.");

// Optional position parameter: FluInfoBarPosition::TopCenter (default) or BottomRight.
FluInfoBarMgr::showInfoBar(window(), FluInfoBarSeverity::Warning, "Be careful.", true, FluInfoBarPosition::BottomRight);
```

### Direct toast without the manager

```cpp
auto toast = new FluInfoBar(FluInfoBarSeverity::Error, window());
toast->setMessage("An error occurred.");
toast->setFixedWidth(270);
toast->setIsOpen(true);
toast->setDisappearDuration(3000);
toast->disappear();
```

## API

### Enum — `FluInfoBarSeverity`

| Value | Description |
|---|---|
| `Informational` | Info icon, blue accent. |
| `Success` | Checkmark icon, green accent. |
| `Warning` | Warning icon, amber accent. |
| `Error` | Error icon, red accent. |

### Constructor

| Signature | Description |
|---|---|
| `FluInfoBar(FluInfoBarSeverity severity = FluInfoBarSeverity::Informational, QWidget* parent = nullptr)` | Create an info bar with the given severity and parent. |

### Public Methods

| Method | Description |
|---|---|
| `FluInfoBarSeverity severity() const` | Get the current severity. |
| `void setSeverity(FluInfoBarSeverity severity)` | Change the severity; updates the icon, accent color, and QSS property selector. |
| `QString title() const` | Get the title text. |
| `void setTitle(const QString& title)` | Set the title text. The title row is hidden automatically when the title is empty. |
| `QString message() const` | Get the message text. |
| `void setMessage(const QString& message)` | Set the message text. |
| `bool isOpen() const` | `true` if the bar is currently open. |
| `void setIsOpen(bool isOpen)` | Open (fade in) or close (fade out) the bar. |
| `bool isClosable() const` | `true` if the close button is shown. |
| `void setIsClosable(bool isClosable)` | Show or hide the close button. |
| `void setDisappearDuration(int disappearDuration)` | Set the auto-disappear delay in milliseconds (toast mode). |
| `void disappear()` | Start the auto-disappear timer; after the duration the bar fades out. |

### Signals

| Signal | Description |
|---|---|
| `isOpenChanged(bool isOpen)` | Emitted when the open state changes. |
| `closeRequested()` | Emitted when the close button is clicked or when a toast finishes disappearing (so the manager can remove/delete it). |

### Slot

| Slot | Description |
|---|---|
| `onThemeChanged()` | Reloads the theme QSS and refreshes the icon/severity visuals. Called on `FluThemeUtils::themeChanged`. |

## FluInfoBarMgr (toast manager)

`FluInfoBarMgr` is a singleton manager that stacks toast banners on a parent widget and positions them with smooth slide animations.

**Position enum — `FluInfoBarPosition`:**

| Value | Description |
|---|---|
| `TopCenter` | Stacked downward from the top-center of the parent (**default**). |
| `BottomRight` | Stacked upward from the bottom-right of the parent. |

**Static methods:**

| Signature | Description |
|---|---|
| `static FluInfoBarMgr* getInstance()` | Get the singleton instance. |
| `static void showInfoBar(QWidget* parentWidget, FluInfoBarSeverity severity, QString text, bool isCloseable = true, FluInfoBarPosition position = FluInfoBarPosition::TopCenter)` | Create and show a toast on *parentWidget*. Sets a fixed width of 270 px; the bar auto-disappears (~800 ms) and is removed/deleted by the manager. |

## Styling / QSS

`FluInfoBar` loads a theme-specific **`FluInfoBar.qss`** on construction and reloads it on `onThemeChanged()`. Severity styling is applied via the dynamic property selector `FluInfoBar[severity="Informational"]` (and `Success` / `Warning` / `Error`) combined with child selectors `#iconLabel`, `#titleLabel`, `#messageLabel`, and `#closeBtn`.

The left **4 px accent stripe** is drawn in `paintEvent` (not QSS), using the severity color resolved per theme:

| Severity | Light accent | Dark / AtomOneDark accent |
|---|---|---|
| Informational | `rgb(0, 90, 158)` | `rgb(118, 185, 237)` |
| Success | `rgb(15, 123, 15)` | `rgb(108, 203, 95)` |
| Warning | `rgb(157, 93, 0)` | `rgb(252, 225, 0)` |
| Error | `rgb(196, 43, 28)` | `rgb(255, 153, 164)` |

```css
/* stylesheet/light/FluInfoBar.qss (excerpt) */
FluInfoBar[severity="Informational"] {
    background-color: rgb(243, 249, 255);
    border: 1px solid rgb(205, 226, 244);
    border-radius: 6px;
}

#iconLabel[severity="Informational"] {
    background-color: rgb(0, 90, 158);
    border-radius: 12px;
    color: white;
}

#titleLabel[severity="Informational"] {
    color: rgb(19, 62, 100);
    font-weight: 600;
}
```

Customize by overriding the QSS file or by calling `FluStyleSheetUtils::setQssByFileName()` with a custom path.

## Styling / Layout notes

- Default **minimum width** is **320 px**; the bar uses an `Expanding` horizontal size policy.
- In toast mode `FluInfoBarMgr` sets a **fixed width of 270 px**.
- When the title is empty the title row is **hidden automatically**.
- The close button is a 28×28 flat button with a Segoe Fluent Icon glyph; it is hidden when `setIsClosable(false)`.

## Notes

1. **Open/close animation** — `setIsOpen(true)` fades the bar in over ~200 ms (OutCubic); `setIsOpen(false)` fades it out over ~250 ms (InOutCubic). The fade is driven by the `opacity` `Q_PROPERTY`.
2. **Toast lifecycle** — When a toast's fade-out completes, `closeRequested()` is emitted; `FluInfoBarMgr` then removes and `deleteLater()`s the bar. If you build a toast directly (without the manager), you are responsible for freeing it.
3. **Close button** — Clicking it emits `closeRequested()` and calls `setIsOpen(false)`.
4. **Theme switching** — The bar listens to `FluThemeUtils::themeChanged` and reloads the QSS and icon glyph on theme change.
5. **Related control** — `FluInfoBarMgr` (toast) is the convenience layer for stacking transient banners; use a plain `FluInfoBar` for persistent, layout-embedded banners.