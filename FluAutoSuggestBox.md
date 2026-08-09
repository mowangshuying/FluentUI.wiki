# FluAutoSuggestBox

> **Languages:** English | [简体中文](FluAutoSuggestBox-zh-CN)

## Overview

`FluAutoSuggestBox` is a text input that shows suggestions as the user types. It is built on `FluWidget` and composes a `QLineEdit` together with a `FluCompleterMenu` (a round-style popup menu). An optional search icon button may be displayed on the right side.

Keys are stored in an internal `std::vector<QString>`, prefix-matched (case-sensitive) against what the user types, sorted, and shown in a popup below the field.

## Usage

### Basic autosuggest

```cpp
#include "controls/FluAutoSuggestBox.h"

auto box = new FluAutoSuggestBox(this);
box->setFixedWidth(300);
box->setKeys({ tr("a"), tr("ab"), tr("abc"), tr("abcd"), tr("abcde") });
```

### Search mode (with search button)

Pass `true` as the first constructor argument to show the search icon button, which emits `searchButtonClicked` when clicked:

```cpp
auto searchBox = new FluAutoSuggestBox(true, this);
searchBox->setFixedWidth(300);
searchBox->setPlaceholderText(tr("Search..."));
searchBox->setKeys({ tr("apple"), tr("banana"), tr("cherry"), tr("date") });

connect(searchBox, &FluAutoSuggestBox::searchButtonClicked, this, [=]() {
    qDebug() << "Search:" << searchBox->getText();
});
```

### Reacting to suggestion selection

```cpp
connect(box, &FluAutoSuggestBox::currentTextChanged, [](const QString& text) {
    qDebug() << "Selected:" << text;
});
connect(box, &FluAutoSuggestBox::currentIndexChanged, [](int idx) {
    qDebug() << "Index:" << idx;
});
```

### Dynamically updating keys

```cpp
box->addKey(tr("new-suggestion"));
box->addKeys({ tr("alpha"), tr("beta") });
box->clearKeys();
```

### Toggle search button at runtime

```cpp
box->setSearch(true);   // show the search icon button
box->setSearch(false);  // hide it (default)
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluAutoSuggestBox(bool isSearch = false, QWidget* parent = nullptr)` | If `isSearch` is `true`, the search icon button is shown. |

### Public methods

| Method | Description |
|--------|-------------|
| `setKeys(std::vector<QString> keys)` | Replace all suggestions (clears then adds). |
| `setKey(QString key)` | Replace all suggestions with a single key. |
| `addKeys(std::vector<QString> keys)` | Append multiple keys (duplicates skipped, list re-sorted). |
| `addKey(QString key)` | Append one key (no-op if duplicate). |
| `clearKeys()` | Remove all suggestion keys. |
| `getText()` / `setText(QString)` | Get or set the text in the line edit. |
| `setPlaceholderText(QString)` / `getPlaceholderText()` | Hint text shown when the field is empty. |
| `setSearch(bool)` / `getSearch()` | Show or hide the search icon button. |
| `setEnabled(bool)` | Enables/disables the line edit and search button. |

### Signals

| Signal | Description |
|--------|-------------|
| `searchButtonClicked()` | Emitted when the search icon button is clicked. |
| `currentTextChanged(QString text)` | Emitted when the user picks a suggestion from the popup. |
| `currentIndexChanged(int index)` | Emitted with the zero-based index of the picked suggestion. |

### Dynamic properties

| Property | Type | Value |
|----------|------|-------|
| `isFocused` | `bool` | `true` while the inner line edit has focus; used by QSS to switch to the focus-border style. |

## Styling / QSS

`FluAutoSuggestBox.qss` defines:

| Selector | Visual effect |
|----------|---------------|
| `FluAutoSuggestBox` | 4px rounded corners, 1px border with darker bottom edge, themed background, `padding: 2px`. |
| `FluAutoSuggestBox:hover` | Slightly shifted background. |
| `FluAutoSuggestBox[isFocused=true]` | 2px accent bottom border. |
| `QLineEdit` (scoped) | Transparent background, no border. |
| `QPushButton` (scoped) | Transparent background; hover shows subtle gray background with 4px radius. |

The popup suggestions use `FluCompleterMenu` styling, which follows the round menu QSS conventions. See `FluCompleterMenu` for its specific QSS selectors.

## Notes

- Matching is **prefix-only and case-sensitive** (`key.indexOf(text) == 0`). Typing "Ab" will not match "abc".
- Keys are sorted alphabetically after every insertion; duplicates are silently dropped.
- The popup is capped at 5 visible items (`m_completerMenu->setMaxVisibleItems(5)`). Scrolling is provided by `FluCompleterMenu` itself.
- `FluAutoSuggestBox` inherits `FluWidget`, not `QLineEdit`. Accessing the raw line edit requires subclassing.
