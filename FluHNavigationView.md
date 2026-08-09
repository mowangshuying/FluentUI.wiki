# FluHNavigationView

> **Languages:** English | [简体中文](FluHNavigationView-zh-CN)

## Overview

`FluHNavigationView` is a horizontal (top-bar) navigation control that implements the WinUI NavigationView pattern arranged horizontally. It is derived from `FluWidget` and is commonly placed at the top of the main window, acting as the top menu bar for switching between top-level sections.

The view is internally divided into three zones: a **left area**, a **mid area** (for IconText items), and a **right area**. When the window is too narrow to display all mid items, excess items are automatically hidden behind a built-in **"More" overflow button** (`FluHNavigationMoreItem`), which drops down a flyout menu for the hidden items — this gives built-in responsive overflow behavior for free.

Each item is identified by a unique **key** (a `QString`); the view emits `keyChanged(QString key)` when the user selects a different item, mirroring WinUI's `SelectionChanged` semantics.

## Usage

Full working example (based on the Gallery's `FluGalleryWindow` pattern):

```cpp
// MainWindow.h
#pragma once
#include "../controls/FluHNavigationView.h"
#include "../controls/FluHNavigationIconTextItem.h"
#include "../controls/FluStackedLayout.h"
#include <QStackedLayout>

class MyWindow : public QWidget
{
    Q_OBJECT
public:
    MyWindow(QWidget *parent = nullptr) : QWidget(parent)
    {
        auto *mainLayout = new QVBoxLayout(this);
        mainLayout->setContentsMargins(0, 0, 0, 0);
        mainLayout->setSpacing(0);

        // 1. Create the horizontal navigation view
        m_hNavView = new FluHNavigationView(this);
        m_hNavView->setObjectName("horizontalNavView");

        // 2. Add top-level items to the mid area (the default zone)
        m_hNavView->insertIconTextItem(FluAwesomeType::Home, tr("Home"), "HomePage");
        m_hNavView->insertIconTextItem(FluAwesomeType::Design, tr("Design guidance"), "DesignGuidancePage");

        // 3. Add sub-items under an existing parent by parent key
        m_hNavView->insertIconTextItem(
            FluAwesomeType::FontSize, tr("Typography"), "TypographyPage", "DesignGuidancePage");
        m_hNavView->insertIconTextItem(
            FluAwesomeType::EmojiTabSymbols, tr("Icons"), "IconsPage", "DesignGuidancePage");

        // 4. Deep nesting is supported — items can have sub-items of their own
        m_hNavView->insertIconTextItem(
            FluAwesomeType::Airplane, tr("2.level"), "2.levelPage", "DesignGuidancePage");
        m_hNavView->insertIconTextItem(
            FluAwesomeType::Airplane, tr("3.level1"), "3.level1Page", "2.levelPage");

        // 5. Place a right-aligned Settings item
        m_hNavView->insertIconTextItem(
            FluAwesomeType::Settings, tr("Setting"), "SettingPage",
            FluHNavigationItemPosition::Right);

        mainLayout->addWidget(m_hNavView);

        // 6. Bind to a page stack
        m_stacked = new QStackedLayout;
        m_stacked->addWidget(new QLabel("Home page"));      // "HomePage"
        m_stacked->addWidget(new QLabel("Design page"));    // "DesignGuidancePage"
        mainLayout->addLayout(m_stacked);

        connect(m_hNavView, &FluHNavigationView::keyChanged, this,
                [this](QString key) { /* switch page based on key */ Q_UNUSED(key); });
    }

private:
    FluHNavigationView *m_hNavView;
    QStackedLayout     *m_stacked;
};
```

When the view is paired with `FluStackedLayout`, the signal handler becomes a one-liner:

```cpp
connect(m_hNavView, &FluHNavigationView::keyChanged,
        this, [this](QString key) { m_layout->setCurrentWidget(key); });
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluHNavigationView(QWidget *parent = nullptr)` | Constructs an empty horizontal navigation view. Default height is **40 px**. |

### Adding items

| Method | Description |
|---|---|
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key, FluHNavigationItemPosition pos = Mid)` | Append a top-level icon+text item to one of the three zones (`Left`, `Mid`, `Right`). Returns the created `FluHNavigationIconTextItem *`. |
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key, const QString &parentItemKey)` | Attach a sub-item under the top-level item identified by `parentItemKey`. Returns `nullptr` if the parent key is not found. |
| `addItemToLayout(QWidget *item, FluHNavigationItemPosition pos)` | Add an arbitrary item widget to a specific zone (for non-IconText items, e.g. custom widgets in left/right slots). |

### Querying items

| Method | Description |
|---|---|
| `getItemByKey(const QString &key)` | Recursively searches all items (top-level + children) and the right slot for the item matching `key`. |
| `getLastSelectedItem()` / `setLastSelectedItem(FluHNavigationItem *item)` | Track the currently selected item. |
| `getHideItems()` | Returns the list of mid-area items that have been hidden by the overflow "More" button. |

### Item state

| Method | Description |
|---|---|
| `clearAllItemsSelectState()` | Deselects all items (including overflowed ones). |
| `updateAllItemsStyleSheet()` | Re-applies QSS on every item — call after theme changes. |
| `setFlyIconTextItem(FluHNavigationFlyIconTextItem *)` / `getFlyIconTextIcon()` | Manage the flyout container used for dropdown sub-menus. |

### Item position enum

```cpp
enum class FluHNavigationItemPosition { Left, Mid, Right };
```

### Signals

| Signal | Description |
|---|---|
| `keyChanged(QString key)` | Emitted when a navigation item is selected. The `key` corresponds to the value set via `insertIconTextItem(...)`. |

### Related item classes

- `FluHNavigationItem` — abstract base, holds `key`, `parentView`, and `itemType` (`Menu` / `IconText` / `Split` / `Search` / `Setting`).
- `FluHNavigationIconTextItem` — a clickable icon+text entry; emits `itemClicked()` and supports nested children via `addItem(...)`.
- `FluHNavigationMoreItem` — the `…` overflow button (auto-managed).
- `FluHNavigationFlyIconTextItem` — the dropdown sub-menu container shown when a parent item with children is clicked.

## Styling / QSS

The view loads its own QSS plus QSS on each child item; three theme variants are provided:

| File | Applied to |
|---|---|
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationView.qss` | The container itself (default: transparent background). |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationIconTextItem.qss` | Each item (selected/hover/pressed/indicator states). |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationFlyIconTextItem.qss` | The dropdown flyout container. |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationMoreItem.qss` | The overflow `…` button. |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationSettingsItem.qss` | Optional settings item variant. |

QSS is applied automatically in the constructor via `FluStyleSheetUtils::setQssByFileName(...)`. To force re-styling (e.g. after theme switch):

```cpp
m_hNavView->updateAllItemsStyleSheet();
```

## Notes

- Default fixed height is **40 px**; resizing width is what triggers the overflow behavior.
- **Overflow behavior is automatic**: in `resizeEvent`, items that don't fit in the mid zone are hidden and moved into `m_hideItems`, which `FluHNavigationMoreItem` exposes as a dropdown flyout.
- **Keys must be unique** within the whole hierarchy — `getItemByKey` returns the first match.
- Parent-child insertion: when a parent item has children, clicking it opens a `FluHNavigationFlyIconTextItem` dropdown instead of emitting `keyChanged`. Only leaf items emit the final `keyChanged` signal.
- For bottom-of-page settings-style entries, use `FluHNavigationSettingsItem` and add it via `addItemToLayout(widget, FluHNavigationItemPosition::Right)`.
- Unlike `FluVNavigationView`, the horizontal view has **no built-in collapse/expand animation**; it simply resizes with its parent.
- `keyChanged` is emitted at the **view level** (not per item), so you only need one signal connection to drive page switching.
