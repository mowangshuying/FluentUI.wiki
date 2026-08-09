# FluRatingControl

> **Languages:** English | [简体中文](FluRatingControl-zh-CN)

## Overview

`FluRatingControl` is a 5-star rating control derived from `FluWidget`. It arranges five `FluStar` labels horizontally. The user hovers over a star to select a rating (1–5); stars to the left of the cursor fill in, stars to the right become empty.

The constructor pre-creates the 5 stars via `addStar()` and the control has a fixed size of 170×45px.

## Usage

### Basic usage

```cpp
#include "controls/FluRatingControl.h"

auto rating = new FluRatingControl(this);
// Default: 5 stars, fixed size 170x45
```

### Reading the current rating

```cpp
int stars = rating->getNum();   // 0..4 (zero-based index of hovered star)
qDebug() << "Rating:" << (stars + 1) << "out of 5";
```

> Note: `getNum()` returns the zero-based index of the last hovered star. Add `1` to display "N out of 5" to users.

### Monitoring hover changes

```cpp
// There is no dedicated signal; poll via getNum() or subclass and
// override eventFilter to emit a custom signal on HoverEnter.
```

### Adding extra star rows (advanced)

```cpp
// addStar() appends 5 more Fluent stars to the layout.
// The rating logic still treats the first 5 as the active row.
rating->addStar();   // adds another star row (advanced use)
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluRatingControl(QWidget* parent = nullptr)` | Constructs the control with 5 pre-created stars and fixed size 170×45. |

### Public methods

| Method | Description |
|--------|-------------|
| `addStar()` | Appends one row of 5 `FluStar` instances to the internal layout. Called automatically by the constructor. Calling it again adds more rows. |
| `getNum()` | Returns the zero-based index (0–4) of the last hovered star. Before any hover, the initial value is 0. |
| `eventFilter(QObject*, QEvent*)` | Handles `HoverEnter` on each star to fill/empty stars based on the hovered position. |

### Public slots

| Slot | Description |
|------|-------------|
| `onThemeChanged()` | Reloads `FluRatingControl.qss` for the current theme. |

### Internal state

| Member | Type | Description |
|--------|------|-------------|
| `m_num` | `int` | Zero-based rating index; updated on each `HoverEnter` event on any star. |
| `m_stars` | `std::vector<FluStar*>` | All `FluStar` instances (5 per `addStar()` call). |

### Dependencies

`FluStar` is a `QLabel` subclass that switches between an empty-star and solid-star icon based on theme. It is not intended for direct use outside `FluRatingControl`.

## Styling / QSS

`FluRatingControl.qss` is minimal — the star icons themselves are theme-colored Pixmaps/Icons painted by `FluStar::onThemeChanged()`.

| Selector | Visual effect |
|----------|---------------|
| `FluRatingControl` | `background-color: transparent; border: 1px solid transparent;` |
| `FluRatingControl:disabled` | `opacity: 0.4;` |

`FluStar` renders either a filled or outlined star icon (theme-colored) via `setEmptyStar()` / `setSolidStar()`.

## Notes

- **Hover-only interaction.** The current implementation updates `m_num` on `HoverEnter` but does not emit a signal. Clicks, key input, and persistent selection are not implemented. To build a production rating widget, subclass and add a `valueChanged(int)` signal and click/keyboard handlers.
- `getNum()` has no setter — the rating cannot be programmatically preset. For a preset rating, subclass and add a `setNum(int)` method that calls `setSolidStar`/`setEmptyStar` on each `FluStar`.
- The control is fixed at 170×45. If you need a larger variant, increase the `FluStar` icon size and adjust the layout spacing.
- Adding additional star rows with `addStar()` does not change the active rating row; `eventFilter` only iterates the first 5 stars (indices 0–4).
