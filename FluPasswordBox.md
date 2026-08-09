# FluPasswordBox

> **Languages:** English | [简体中文](FluPasswordBox-zh-CN)

## Overview

`FluPasswordBox` is a single-line password entry control derived from `FluWidget`. It composes a `QLineEdit` (in `Password` echo mode) and an eye-icon `QPushButton` that temporarily reveals the password when pressed. The control supports a configurable mask character and automatic theme switching.

## Usage

### Basic password box

```cpp
#include "controls/FluPasswordBox.h"

auto passwordBox = new FluPasswordBox(this);
passwordBox->setFixedWidth(240);
```

### Custom mask character

By default, `QLineEdit` uses the platform's default password bullet. You can force a specific Unicode code point with `setMaskC`. `0x2A` is the `*` character:

```cpp
auto passwordBox = new FluPasswordBox(this);
passwordBox->setMaskC(0x2A);   // show '*' instead of bullets
passwordBox->setFixedWidth(240);
```

### Disabling

```cpp
passwordBox->setEnabled(false);   // disables the line edit and reveal button
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluPasswordBox(QWidget* parent = nullptr)` | Constructs the password box with a `QLineEdit` + reveal `QPushButton`. |

### Public methods

| Method | Description |
|--------|-------------|
| `setMaskC(unsigned maskC)` | Sets the password mask character by Unicode code point (e.g. `0x2A` for `*`). Implemented by setting the `maskC` property on the internal `QLineEdit`, which QSS picks up via `lineedit-password-character`. |
| `setEnabled(bool enabled)` | Enables or disables both the line edit and the reveal button. |
| `eventFilter(QObject*, QEvent*)` | Tracks focus in/out on the line edit (to set the `isFocused` property) and press/releases on the reveal button (to toggle echo mode). |

### Public slots

| Slot | Description |
|------|-------------|
| `onThemeChanged()` | Refreshes the reveal icon and reloads `FluPasswordBox.qss` for the current theme. |

### Dynamic properties

| Property | Type | Value |
|----------|------|-------|
| `isFocused` | `bool` | `true` while the inner line edit has focus; used by QSS to switch to the focus-border style. |
| `maskC` | `unsigned` | The mask character code point set via `setMaskC`; matched in QSS by `QLineEdit[maskC="42"]`. |

## Styling / QSS

`FluPasswordBox.qss` defines:

| Selector | Visual effect |
|----------|---------------|
| `FluPasswordBox` | 4px rounded corners, 1px border with darker bottom edge, themed background, `padding: 2px`. |
| `FluPasswordBox:hover` | Slightly shifted background. |
| `FluPasswordBox[isFocused=true]` | 2px accent bottom border. |
| `QLineEdit` (scoped) | Transparent background, no border — delegates all visuals to the parent. |
| `QLineEdit[maskC="42"]` | `lineedit-password-character: 42;` renders `*` instead of the platform bullet. |
| `QPushButton` (scoped) | Transparent background, no border; hover shows subtle gray background. |

The accent bottom indicator on focus is drawn by `FluStyleSheetUtils::drawBottomLineIndicator` inside `paintEvent`.

## Notes

- The reveal button toggles `echoMode` only while the mouse is held down (`MouseButtonPress` → `Normal`, `MouseButtonRelease` → `Password`). Releasing outside the button keeps the password masked.
- `FluPasswordBox` inherits `FluWidget`, not `QLineEdit`. Access the text via the inherited `FluWidget` child — the inner `QLineEdit* m_edit` is `protected` and not directly exposed. For most use cases, treat the control as an opaque form element; if you need text access, subclass or add a public accessor.
- The control has a fixed height of 32px. Width is flexible — call `setFixedWidth` to size it.
