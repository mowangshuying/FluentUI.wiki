# FluInfoBadge

> **Languages:** English | [简体中文](FluInfoBadge-zh-CN)

## Overview

`FluInfoBadge` is a small notification badge that attaches to a target widget, typically positioned at the top-right corner. It displays a numeric value (capped at "99+"), with color-coded severity levels and a pop animation when the value changes.

**Base class:** `QLabel`
**Header:** `#include "controls/FluInfoBadge.h"`

Key characteristics:
- Positioned at the **top-right corner** of the target widget (centered on the corner).
- Values above 99 display as **"99+"**.
- Values of **0 or below** automatically **hide** the badge.
- Four severity levels: `Info`, `Suc`, `Warn`, `Error` -- each with its own QSS-driven color.
- **Pop animation** (180 ms OutBack easing) triggers on every `setValue()` call.
- Follows the target widget via an **event filter** -- repositions on move/resize, hides when target hides.
- Transparent, non-interactive overlay (`WA_TranslucentBackground` + `WA_TransparentForMouseEvents`).

## Usage

### Basic badge with static value

```cpp
#include "controls/FluInfoBadge.h"

auto targetWidget = new QWidget(parentWidget);
targetWidget->setFixedSize(40, 40);
targetWidget->setStyleSheet("background-color:gray;border-radius:4px;");
targetWidget->move(50, 30);

// Static factory: parent, target, level, value
FluInfoBadge::setInfoBadge(parentWidget, targetWidget, FluInfoBadgeLevel::Info, 1);
```

### Different levels and values

```cpp
auto w1 = new QWidget(parent); w1->setFixedSize(40, 40); w1->move(50, 30);
auto w2 = new QWidget(parent); w2->setFixedSize(40, 40); w2->move(150, 30);
auto w3 = new QWidget(parent); w3->setFixedSize(40, 40); w3->move(250, 30);

FluInfoBadge::setInfoBadge(parent, w1, FluInfoBadgeLevel::Info,  1);
FluInfoBadge::setInfoBadge(parent, w2, FluInfoBadgeLevel::Warn,  22);
FluInfoBadge::setInfoBadge(parent, w3, FluInfoBadgeLevel::Error, 333);  // displays "99+"
```

### Interactive value update

```cpp
auto targetBtn = new FluPushButton(tr("Click to Increment"), parentWidget);
targetBtn->move(50, 30);

auto badge = FluInfoBadge::setInfoBadge(parentWidget, targetBtn, FluInfoBadgeLevel::Suc, 1);

QObject::connect(targetBtn, &FluPushButton::clicked, [=]() {
    badge->setValue(badge->getValue() + 1);  // pop animation on each click
});
```

### Changing level at runtime

```cpp
FluInfoBadge* badge = FluInfoBadge::setInfoBadge(parent, target, FluInfoBadgeLevel::Info, 5);

// Later, escalate to error level
badge->setLevel(FluInfoBadgeLevel::Error);
```

### Hiding a badge programmatically

```cpp
FluInfoBadge* badge = FluInfoBadge::setInfoBadge(parent, target, FluInfoBadgeLevel::Info, 5);

// Setting value to 0 automatically hides the badge
badge->setValue(0);
```

## API

### Enum -- `FluInfoBadgeLevel` (global, defined in `FluInfoBadge.h`)

| Value | QSS property string | Typical use | Light color | Dark color |
|---|---|---|---|---|
| `Info` | `"Info"` | Informational | `rgb(0,90,158)` | `rgb(118,185,237)` |
| `Suc` | `"Suc"` | Success | `rgb(15,123,15)` | `rgb(108,203,95)` |
| `Warn` | `"Warn"` | Warning | `rgb(157,93,0)` | `rgb(252,225,0)` |
| `Error` | `"Error"` | Error / alert | `rgb(196,43,28)` | `rgb(255,153,164)` |

### Enum -- `FluInfoBadge::AnimState`

| Value | Description |
|---|---|
| `Idle` | No animation running |
| `Scaling` | Pop scale animation in progress |

### Static Methods

| Signature | Description |
|---|---|
| `static FluInfoBadge* setInfoBadge(QWidget* parent, QWidget* target, FluInfoBadgeLevel level, int value = 0)` | Factory that creates a badge attached to *target*. Returns the created instance (owned by *parent*). Returns `nullptr` if *parent* or *target* is `nullptr`. |

### Public Methods

| Method | Description |
|---|---|
| `void setValue(int value)` | Set the badge value. Triggers pop animation. Values <= 0 hide the badge. Values > 99 display as "99+". |
| `int getValue() const` | Get the current badge value. |
| `void setLevel(FluInfoBadgeLevel level)` | Set the severity level. Updates the QSS `level` property and repaints. |
| `FluInfoBadgeLevel getLevel() const` | Get the current severity level. |
| `void setTarget(QWidget* target)` | Attach the badge to a different target widget. Installs an event filter on the new target. |
| `QWidget* getTarget() const` | Get the current target widget. |
| `void setBadgeColor(QColor color)` | Override the badge fill color manually (bypasses QSS level color). |
| `QColor getBadgeColor() const` | Get the current badge fill color. |
| `void setAnimScale(qreal scale)` | Set the animation scale (driven internally by the pop animation). |
| `qreal getAnimScale() const` | Get the current animation scale. |

### Public Slots

| Slot | Description |
|---|---|
| `void onThemeChanged()` | Reloads the QSS file for the current theme. Connected automatically in the constructor. |

### Qt Properties

| Property | Type | Description |
|---|---|---|
| `badgeColor` | `QColor` | The badge background fill color. Set via QSS `qproperty-badgeColor` per level. |
| `animScale` | `qreal` | Scale factor for the pop animation (1.0 = normal size). |

## Styling / QSS

`FluInfoBadge` loads `FluInfoBadge.qss` on construction and on every theme change. The QSS uses the `level` dynamic property to apply per-level colors.

**Light theme:**
```css
FluInfoBadge {
    padding: 1px 3px 1px 3px;
    color: white;
}
FluInfoBadge[level="Info"]  { color: white; qproperty-badgeColor: rgb(0, 90, 158); }
FluInfoBadge[level="Suc"]   { color: white; qproperty-badgeColor: rgb(15, 123, 15); }
FluInfoBadge[level="Warn"]  { color: white; qproperty-badgeColor: rgb(157, 93, 0); }
FluInfoBadge[level="Error"] { color: white; qproperty-badgeColor: rgb(196, 43, 28); }
```

**Dark theme:**
```css
FluInfoBadge {
    padding: 1px 3px 1px 3px;
    color: black;
}
FluInfoBadge[level="Info"]  { color: black; qproperty-badgeColor: rgb(118, 185, 237); }
FluInfoBadge[level="Suc"]   { color: black; qproperty-badgeColor: rgb(108, 203, 95); }
FluInfoBadge[level="Warn"]  { color: black; qproperty-badgeColor: rgb(252, 225, 0); }
FluInfoBadge[level="Error"] { color: black; qproperty-badgeColor: rgb(255, 153, 164); }
```

**AtomOneDark theme:**
```css
FluInfoBadge {
    padding: 1px 3px 1px 3px;
    color: black;
    border-radius: 8px;
    min-height: 14px;
    min-width: 14px;
}
FluInfoBadge[level="Info"]  { color: black; qproperty-badgeColor: rgb(82, 139, 255); }
FluInfoBadge[level="Suc"]   { color: black; qproperty-badgeColor: rgb(108, 203, 95); }
FluInfoBadge[level="Warn"]  { color: black; qproperty-badgeColor: rgb(252, 225, 0); }
FluInfoBadge[level="Error"] { color: black; qproperty-badgeColor: rgb(255, 153, 164); }
```

## Notes

1. **Positioning** -- The badge is positioned at the top-right corner of the target: `x = target->x() + target->width() - badge->width() / 2`, `y = target->y() - badge->height() / 2`. Position is clamped within parent bounds.
2. **Automatic lifecycle** -- The badge installs an event filter on the target. If the target's `ParentChange` event fires, the badge deletes itself. If the target is destroyed, the badge also deletes itself (connected to `QObject::destroyed`).
3. **Visibility logic** -- The badge is hidden automatically when:
   - The value is set to 0 or below.
   - The target widget is hidden.
   The badge is shown automatically when the target is shown and the value is > 0.
4. **Pop animation** -- Every `setValue()` call triggers a scale animation from 0.6 to 1.0 over 180 ms with OutBack easing, creating a bouncy "pop" effect.
5. **Mouse transparent** -- `WA_TransparentForMouseEvents` is set, so the badge never intercepts mouse events. Clicks pass through to the underlying target.
6. **Text rendering** -- The value is drawn by the custom `paintEvent`, not by the `QLabel` text mechanism. The `QLabel::text()` holds the string representation but painting uses `QPainter::drawText` with transform scaling.
