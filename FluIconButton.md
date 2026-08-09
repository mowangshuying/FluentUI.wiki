# FluIconButton

> **Languages:** English | [简体中文](FluIconButton-zh-CN)

## Overview

`FluIconButton` is a Fluent Design icon button. It inherits directly from `QPushButton` and renders icons from the **Segoe Fluent Icons** font via the `FluAwesomeType` enum. Key features:

- Display any of 2300+ Fluent icons by specifying a `FluAwesomeType` value.
- Optional **two-state icon animation**: provide two icon types; clicking the button temporarily swaps to the second icon for 500 ms, then reverts.
- `noBorder` property for a borderless variant via the QSS selector `[noBorder=true]`.
- Automatic theme-aware QSS loading and icon color refresh on theme change.

Default fixed size is **30 × 30 px** (when constructed with an icon type); icon size is **20 × 20 px**.

## Usage

### Single icon button

```cpp
#include "controls/FluIconButton.h"

auto btn = new FluIconButton(FluAwesomeType::Wifi, this);
```

### Two-state icon button (temporary icon swap on click)

```cpp
// Shows Wifi by default; on click, switches to Accept for 500ms, then reverts
auto btn = new FluIconButton(FluAwesomeType::Wifi, FluAwesomeType::Accept, this);
```

### Default constructor (no icon)

```cpp
auto btn = new FluIconButton(this);
btn->setType(FluAwesomeType::Settings);
```

### Borderless variant

```cpp
auto btn = new FluIconButton(FluAwesomeType::Delete, this);
btn->setNoBorder(true);
```

### Change icon programmatically

```cpp
btn->setType(FluAwesomeType::Save);       // change current icon
btn->setType1(FluAwesomeType::Play);      // change primary (resting) icon
btn->setType2(FluAwesomeType::Pause);     // change secondary (clicked) icon
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluIconButton(QWidget *parent = nullptr)` | Creates an empty icon button. Use `setType()` to assign an icon. |
| `FluIconButton(FluAwesomeType type1, QWidget *parent = nullptr)` | Creates a button with a single icon (30 × 30 px). |
| `FluIconButton(FluAwesomeType type1, FluAwesomeType type2, QWidget *parent = nullptr)` | Creates a two-state icon button. On click, the icon changes to `type2` for 500 ms, then reverts to `type1`. |

### Methods

| Method | Description |
|---|---|
| `void setType(FluAwesomeType type)` | Sets the currently displayed icon. |
| `void setType1(FluAwesomeType type)` | Sets the primary (resting) icon. Also updates the current display. |
| `void setType2(FluAwesomeType type)` | Sets the secondary (transient) icon used in two-state mode. Also updates the current display. |
| `void setNoBorder(bool isNoBorder)` | When `true`, renders the button without a border. |

### Signals (inherited from QPushButton)

| Signal | Description |
|---|---|
| `clicked(bool checked = false)` | Emitted when the button is clicked. |

### Public Slots

| Slot | Description |
|---|---|
| `void onThemeChanged()` | Reloads QSS and refreshes the icon color for the new theme. |

### Protected Members

| Member | Type | Description |
|---|---|---|
| `m_type` | `FluAwesomeType` | Currently displayed icon type. |
| `m_type1` | `FluAwesomeType` | Primary icon type. |
| `m_type2` | `FluAwesomeType` | Secondary (transient) icon type. |
| `m_penColor` | `QColor` | Icon pen color. |
| `m_timer` | `QTimer*` | 500 ms timer for two-state revert. |
| `m_isClicked` | `bool` | Click state flag. |

## Styling / QSS

`FluIconButton` loads `FluIconButton.qss` on construction and on theme change. The QSS lives in `stylesheet/{light,dark,atomOneDark}/FluIconButton.qss`.

Key QSS states:

| State | Selector |
|---|---|
| Normal | `FluIconButton { ... }` |
| Hover | `FluIconButton:hover { ... }` |
| Borderless | `FluIconButton[noBorder=true] { border: none; }` |
| Borderless hover | `FluIconButton[noBorder=true]:hover { ... }` |
| Disabled | `FluIconButton:disabled { ... }` |
| Borderless disabled | `FluIconButton[noBorder=true]:disabled { background-color: transparent; }` |

Theme switching is handled via `FluThemeUtils::setTheme(FluTheme)`. When the theme changes, `onThemeChanged()` reloads QSS and regenerates the icon pixmap with the correct theme color.

## Notes

- `FluIconButton` inherits from `QPushButton`, **not** from `FluPushButton`. It has its own QSS file and theme handling.
- The two-state icon swap uses an internal `QTimer` with a 500 ms interval. This timer starts on every `clicked` signal.
- Ensure the `FluAwesomeType` value you pass is valid; an invalid enum value may cause a crash when generating the icon pixmap.
- Icon size is hardcoded to 20 × 20 px inside the button. The button's `iconSize` is set to `QSize(20, 20)`.
- The `noBorder` property triggers `style()->polish()` to refresh the QSS property selector.
- To set window icon or other QPixmap-based icons, use `QPushButton::setIcon(QIcon)` directly instead of `setType()`.
