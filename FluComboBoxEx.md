# FluComboBoxEx

> **Languages:** English | [简体中文](FluComboBoxEx-zh-CN)

## Overview

`FluComboBoxEx` is a custom Fluent Design combo box (drop-down list) control. It uses a round-cornered indicator menu (`FluIndicatorRoundMenu`) as its drop-down and features animated chevron rotation, item icons (including Fluent icons), placeholder text, keyboard navigation, and full theme support.

**Base class:** `FluWidget`

**Header:** `#include "controls/FluComboBoxEx.h"`

## Usage

### Basic combo box with items

```cpp
#include "controls/FluComboBoxEx.h"

auto comboBox = new FluComboBoxEx(this);
comboBox->setFixedWidth(200);
comboBox->move(50, 50);
comboBox->addItem("Blue");
comboBox->addItem("Green");
comboBox->addItem("Red");
comboBox->addItem("Yellow");

// React to selection change
connect(comboBox, &FluComboBoxEx::currentTextChanged, [](const QString& text) {
    qDebug() << "Selected:" << text;
});
```

### Combo box with placeholder text

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->setFixedWidth(200);
comboBox->setPlaceholderText("Select a fruit...");
comboBox->addItem("Apple");
comboBox->addItem("Banana");
comboBox->addItem("Cherry");
```

### Combo box with Fluent icons

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->setFixedWidth(200);

// Add items with Fluent icon types
comboBox->addItem(FluAwesomeType::Settings, "Settings");
comboBox->addItem(FluAwesomeType::Delete, "Delete");
comboBox->addItem(FluAwesomeType::Share, "Share");

// Set a leading icon on the combo box itself
comboBox->setIcon(FluAwesomeType::Emoji2);
```

### Combo box with QIcon items

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItem(QIcon(":/icons/star.png"), "Favorite");
comboBox->addItem(QIcon(":/icons/bookmark.png"), "Bookmark");
```

### Batch add items

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItems(QStringList {"Option A", "Option B", "Option C"});
```

### Programmatic control

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItem("First");
comboBox->addItem("Second");
comboBox->addItem("Third");
comboBox->addItem("Fourth");

// Set current selection by index
comboBox->setCurrentIndex(2);  // Selects "Third"

// Find item by text
int idx = comboBox->findText("Fourth");
if (idx >= 0)
    comboBox->setCurrentIndex(idx);

// Insert an item at a specific position
comboBox->insertItem(1, "Inserted");

// Remove an item
comboBox->removeItem(0);

// Clear all items
comboBox->clear();
```

### Disable specific items

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItem("Option A");
comboBox->addItem("Option B (disabled)");
comboBox->addItem("Option C");

comboBox->setItemEnabled(1, false);  // Disable the second item
```

## API

### Q_PROPERTY

| Property | Type | Description |
|----------|------|-------------|
| `currentIndex` | `int` | Index of the currently selected item. -1 means no selection. |
| `currentText` | `QString` | Text of the currently selected item. Read-only (set via setCurrentIndex). |
| `placeholderText` | `QString` | Placeholder text shown when no item is selected. |
| `editable` | `bool` | Editable flag (stored but inline editing is not implemented). |
| `chevronRotation` | `qreal` | Current rotation angle of the chevron icon (0–180°). Animated internally. |

### Constructors

| Method | Description |
|--------|-------------|
| `FluComboBoxEx(QWidget* parent = nullptr)` | Creates an empty combo box. |

### Item Management

| Method | Description |
|--------|-------------|
| `void addItem(QString text)` | Appends a text-only item. |
| `void addItem(FluAwesomeType type, QString text)` | Appends an item with a Fluent icon. |
| `void addItem(QIcon icon, QString text)` | Appends an item with a QIcon. |
| `void addItems(const QStringList& texts)` | Appends multiple text items. |
| `void addTextItem(QString text)` | Appends a text item (same as `addItem(text)`). |
| `void addIconTextItem(FluAwesomeType type, QString text)` | Appends an icon+text item (same as `addItem(type, text)`). |
| `void insertItem(int index, QString text)` | Inserts a text item at the given index. |
| `void insertItem(int index, FluAwesomeType type, QString text)` | Inserts an icon+text item at the given index. |
| `void removeItem(int index)` | Removes the item at the given index. |
| `void clear()` | Removes all items. |

### Item Access

| Method | Description |
|--------|-------------|
| `int count() const` | Returns the number of items. |
| `int currentIndex() const` | Returns the current selected index (-1 if none). |
| `QString currentText() const` | Returns the text of the current item. |
| `QString itemText(int index) const` | Returns the text of the item at index. |
| `QIcon itemIcon(int index) const` | Returns the icon of the item at index. |
| `bool isItemEnabled(int index) const` | Returns whether the item is enabled. |
| `QString itemToolTip(int index) const` | Returns the tooltip of the item. |

### Item Mutation

| Method | Description |
|--------|-------------|
| `void setItemText(int index, const QString& text)` | Sets the text of the item at index. |
| `void setItemIcon(int index, const QIcon& icon)` | Sets the icon of the item at index. |
| `void setItemEnabled(int index, bool enabled)` | Enables/disables the item at index. |
| `void setItemToolTip(int index, const QString& tooltip)` | Sets the tooltip of the item at index. |

### Search

| Method | Description |
|--------|-------------|
| `int findText(const QString& text) const` | Returns the index of the first item with the given text, or -1 if not found. |

### Configuration

| Method | Description |
|--------|-------------|
| `void setCurrentIndex(int index)` | Sets the current selected index. |
| `void setMaxVisibleItems(int num)` | Sets the maximum number of visible items in the drop-down. |
| `void setPlaceholderText(const QString& text)` | Sets the placeholder text. |
| `void setEditable(bool editable)` | Sets the editable flag (inline editing not yet implemented). |
| `void setEnabled(bool enabled)` | Enables/disables the combo box. |
| `void setIcon(FluAwesomeType type)` | Sets a leading Fluent icon on the text button. |
| `void setText(QString text)` | Sets the display text directly (bypasses item system). |

### Sub-widget Access

| Method | Description |
|--------|-------------|
| `QPushButton* getTextBtn()` | Returns the internal text display button. |
| `QPushButton* getIconBtn()` | Returns the internal chevron icon button. |

### Keyboard Navigation

| Key | Behavior |
|-----|----------|
| Up Arrow | Selects the previous item (wraps to last). |
| Down Arrow | Selects the next item (wraps to first). |
| Enter / Return | Opens the drop-down menu. |
| Escape | Closes the drop-down menu. |

### Signals

| Signal | Description |
|--------|-------------|
| `void clicked()` | Emitted when the combo box is clicked (opens the drop-down). |
| `void currentIndexChanged(int index)` | Emitted when the current index changes. |
| `void currentTextChanged(const QString& text)` | Emitted when the current text changes. |
| `void activated(int index)` | Emitted when an item is activated. |
| `void highlighted(int index)` | Emitted when an item is highlighted. |
| `void chevronRotationChanged(qreal rotation)` | Emitted during chevron animation. |

## Styling / QSS

`FluComboBoxEx` is styled via `FluComboBoxEx.qss`, available in three themes.

Key QSS selectors and properties (light theme):

```css
/* Main container */
FluComboBoxEx {
    background-color: rgb(251, 251, 251);
    border: 1px solid rgb(229, 229, 229);
    border-radius: 4px;
}

FluComboBoxEx:hover {
    background-color: rgb(241, 241, 241);
    border: 1px solid rgb(220, 220, 220);
}

FluComboBoxEx:pressed {
    background-color: rgb(231, 231, 231);
    border: 1px solid rgb(210, 210, 210);
}

FluComboBoxEx:disabled {
    background-color: rgb(249, 249, 249);
    border: 1px solid rgb(238, 238, 238);
}

/* Text button (internal) */
#textBtn {
    color: rgb(57, 57, 57);
    text-align: left;
    background-color: transparent;
    border: 1px solid transparent;
}

/* Placeholder text style */
#textBtn[isPlaceholder="true"] {
    color: rgb(117, 117, 117);
}

/* Icon/chevron button (internal) */
#iconBtn {
    background-color: transparent;
    border: 1px solid transparent;
}
```

The drop-down menu is implemented by `FluIndicatorRoundMenu` which has its own styling. The chevron icon rotates 0° → 180° when the menu opens (and back when it closes), animated over 200ms with `OutQuad` easing.

The placeholder text uses a QSS property selector `#textBtn[isPlaceholder="true"]` combined with `style()->polish()` to switch between normal and dimmed text color.

## Notes

- `FluComboBoxEx` is a **custom control** — it does NOT inherit from `QComboBox`. The drop-down is a `FluIndicatorRoundMenu` (a styled `QMenu` subclass), not a standard combo popup.
- **First item auto-selection:** When the first item is added to an empty combo box, it is automatically selected (currentIndex becomes 0).
- The `setEditable(bool)` method stores the flag but inline text editing is not implemented in the current version.
- The chevron animation rotates the `ChevronDown` Fluent icon from 0° (closed) to 180° (open), giving a visual expansion cue.
- The internal `m_textBtn` and `m_iconBtn` are `QPushButton` instances. Their `objectName` values are `"textBtn"` and `"iconBtn"` respectively, used as QSS selectors.
- `findText()` performs exact case-sensitive string matching.
- Inserting or removing items adjusts `currentIndex` automatically to maintain the same logical selection when possible.
- The combo box has a default height of 30px. Use `setFixedWidth()` to set the desired width as there is no intrinsic width.
