# FluVNavigationView

> **Languages:** English | [简体中文](FluVNavigationView-zh-CN)

## Overview

`FluVNavigationView` is a vertical (side-rail) navigation control implementing the WinUI NavigationView pattern arranged on the left side of the window. Derived from `FluWidget`, it is the primary container the FluentUI Gallery uses to switch between its 59 sample pages.

The view has a built-in three-section layout:

- **Top area** — a collapsible hamburger menu button (`FluVNavigationMenuItem`) plus an auto-complete search box (`FluVNavigationSearchItem`).
- **Mid area** — a scrollable list of `FluVNavigationIconTextItem` items (the main list).
- **Bottom area** — typically hosts a `FluVNavigationSettingsItem`.

Key behavioral features:

- **Collapse/expand animation**: clicking the menu button shrinks the view from `viewWidth` (default 300 px) down to 40 px (icons only) with a 250 ms ease-out animation, and vice versa. Items' labels are hidden when collapsed and restored when expanded.
- **Built-in search**: the search box auto-completes against every item's label and emits `searchKeyChanged(QString key)` when an entry is selected.
- **Deep hierarchical items**: items may have sub-items, forming a tree; clicking a parent item expands its children in-place (when long) or opens a flyout (when short).
- **Key-based dispatch**: each item has a unique `key`; the view emits `keyChanged(QString key)` when the user navigates.

## Usage

Minimal compilable example (mirrors Gallery's `makeBasicInputVNavItem` / `makeSettingsVNavItem`):

```cpp
#include "../controls/FluVNavigationView.h"
#include "../controls/FluVNavigationIconTextItem.h"
#include "../controls/FluVNavigationSettingsItem.h"
#include "../controls/FluStackedLayout.h"

auto *vNavView = new FluVNavigationView(this);
vNavView->setViewWidth(300);

// 1. Add top-level items to the (scrollable) mid area
vNavView->insertIconTextItem(FluAwesomeType::Home, tr("Home"), "HomePage");
vNavView->insertIconTextItem(FluAwesomeType::CheckboxComposite, tr("Basic input"), "BasicInputPage");

// 2. Add sub-items by parent key
vNavView->insertIconTextItem(FluAwesomeType::None, tr("Button"), "ButtonPage", "BasicInputPage");
vNavView->insertIconTextItem(FluAwesomeType::None, tr("CheckBox"), "CheckBoxPage", "BasicInputPage");

// 3. Add a settings item to the bottom area
auto *settingsItem = new FluVNavigationSettingsItem(FluAwesomeType::Settings, tr("Setting"), this);
settingsItem->setKey("SettingPage");
vNavView->addItemToBottomLayout(settingsItem);
connect(settingsItem, &FluVNavigationSettingsItem::itemClicked,
        this, [stackedLayout]() { stackedLayout->setCurrentWidget("SettingPage"); });

// 4. Build the search-key index after all items are added
vNavView->updateSearchKeys();

// 5. Hook up page switching
auto *stackedLayout = new FluStackedLayout;
connect(vNavView, &FluVNavigationView::keyChanged,
        this, [stackedLayout](QString key) { stackedLayout->setCurrentWidget(key); });
connect(vNavView, &FluVNavigationView::searchKeyChanged,
        this, [stackedLayout](QString key) { stackedLayout->setCurrentWidget(key); });
```

### Toggling collapsed / expanded programmatically

```cpp
if (vNavView->isLong())
    vNavView->collapseView();   // snaps immediately to icon-only width
else
    vNavView->expandView();     // snaps to viewWidth
```

For the animated toggle (what the hamburger button does), just call:

```cpp
vNavView->onMenuItemClicked();
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluVNavigationView(QWidget *parent = nullptr)` | Constructs the view. Default `viewWidth` is 300 px; default `isLong` is `true`. |

### Adding items

| Method | Description |
|---|---|
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key)` | Add an item to the **mid (scrollable)** area. Returns the created `FluVNavigationIconTextItem *`. |
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key, const QString &parentItemKey)` | Attach a sub-item under the item identified by `parentItemKey`. Returns `nullptr` if the parent is not found or not an IconText item. |
| `addItemToTopLayout(QWidget *item)` | Add any widget to the top zone (above the search box position). |
| `addItemToMidLayout(QWidget *item)` | Add to the scrollable mid area (cast as `FluVNavigationIconTextItem`). Prefer `insertIconTextItem` for normal icon+text items. |
| `addItemToBottomLayout(QWidget *item)` | Add to the fixed bottom zone (used for settings items). The item is cast as `FluVNavigationItem`. |

### Querying items

| Method | Description |
|---|---|
| `getItemByKey(QString key)` | Look up any item (including sub-items) by key. |
| `getItemByText(QString text)` | Look up by the visible label text (used internally by the search box). |
| `getAllItems()` | Returns **all** items flat (top/mid/bottom + recursive children). |
| `getAllItemsKeys()` | Just the keys. |
| `getAllItemsTexts()` | Just the visible label texts (IconText + Settings only). |

### Collapse / expand

| Method | Description |
|---|---|
| `expandView()` | Immediately show all labels and stretch items to `viewWidth`. |
| `collapseView()` | Immediately hide labels and shrink items to 40 px width. |
| `collapseDownView()` | Programmatically collapse every expanded parent item (called before animating collapse). |
| `onMenuItemClicked()` *(slot)* | Toggle with the 250 ms animation — what the hamburger button triggers. |
| `isLong()` / `setLong(bool)` | Whether the view is currently in "expanded / labels visible" mode. |
| `setViewWidth(int width)` | Sets the expanded width and resizes all items accordingly. |
| `getViewWidth()` | Returns the current expanded width. |
| `calcViewWidthByIsLong()` | Returns `40 + margins` when collapsed, `viewWidth` when expanded. |

### Search box

| Method | Description |
|---|---|
| `updateSearchKeys()` | Must be called after all items are added so the search box has the full list to auto-complete against. |
| `hideSearchItem()` / `showSearchItem()` | Show/hide the built-in search box. |

### Menu button

| Method | Description |
|---|---|
| `hideMenuItem()` / `showMenuItem()` | Show/hide the built-in hamburger button. |
| `setOnlyCollapseView(bool hideMenuAndSearch)` | Force the view to collapsed mode and optionally hide both the menu button and the search box. |

### Item state

| Method | Description |
|---|---|
| `clearAllItemsSelectState()` | Deselect every item. |
| `updateAllItemsStyleSheet()` | Re-apply QSS across all items. |

### Signals

| Signal | Description |
|---|---|
| `keyChanged(QString key)` | Emitted when a navigation item is clicked and a new page should be shown. |
| `searchKeyChanged(QString key)` | Emitted when the user picks a match from the search box's auto-complete list. |

### Related item classes

| Class | Role |
|---|---|
| `FluVNavigationItem` | Base class; holds `key`, `itemType`, `state` (Expanding/Collapsed/etc.), `isLong`. |
| `FluVNavigationIconTextItem` | Clickable icon+text item (hierarchical). Emits `itemClicked()`. Supports children via `addItem(...)`. |
| `FluVNavigationSettingsItem` | Settings-style item; emplaced via `addItemToBottomLayout`. Also emits `itemClicked()`. |
| `FluVNavigationMenuItem` | The hamburger button (managed by the view). |
| `FluVNavigationSearchItem` | The auto-complete search box (managed by the view). |
| `FluVNavigationFlyIconTextItem` | Flyout sub-menu shown when a parent item with children is clicked while the view is collapsed. |

## Styling / QSS

The view loads QSS for itself and its children; three theme variants ship out of the box:

| File | Applied to |
|---|---|
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationView.qss` | Container — background color plus internal scrollbar styling (object names `#widget1`, `#widget2`, `#widget3`, `#srollArea`). |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationIconTextItem.qss` | Each list item (hover/select/pressed indicator states). |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationMenuItem.qss` | Hamburger button. |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationSearchItem.qss` | Auto-complete search box. |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationSettingsItem.qss` | Settings item at the bottom of the rail. |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationFlyIconTextItem.qss` | Flyout sub-menu container. |

QSS is auto-applied at construction time via `FluStyleSheetUtils::setQssByFileName("FluVNavigationView.qss", this, theme)`. To manually refresh after a theme change:

```cpp
vNavView->updateAllItemsStyleSheet();
// each FluvNavigationIconTextItem also listens to FluThemeUtils::themeChanged automatically
```

The light theme paints the rail `rgb(243, 243, 243)`; the internal vertical scrollbar is thin (4 px) and transparent-track.

## Notes

- **`updateSearchKeys()` must be called after all items are added**, otherwise the search box will appear empty.
- `collapseView()` snaps immediately; for animated collapse use `onMenuItemClicked()` (which wraps a 250 ms `QPropertyAnimation` on `FluValueObject::value`).
- **Only leaf items emit `keyChanged`**. Clicking a parent item expands its children inline (when `isLong`) or opens a flyout (when collapsed); the selection signal is not emitted until the user reaches a leaf.
- `SettingsItem` is a **separate class** from `IconTextItem`; it lives in the bottom area and emits its own `itemClicked()` signal, so connect it manually to `stackedLayout->setCurrentWidget(...)`.
- Item keys must be unique across the entire hierarchy — `getItemByKey` returns the first match.
- `setViewWidth(int)` is the correct way to resize the rail; it also re-lays-out every item.
- When embedding `FluVNavigationView` in a layout, call `setFixedWidth(m_vNavView->calcViewWidthByIsLong())` after switching between collapsed/expanded programmatically to keep the parent layout consistent.
- The view exposes `std::vector<FluVNavigationItem *>` (not `QList`) — this is consistent with the C++17 STL-first style of the rest of the codebase.
