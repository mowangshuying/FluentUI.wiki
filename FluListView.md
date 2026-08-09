# FluListView
> **Languages:** English | [简体中文](FluListView-zh-CN)

## Overview

`FluListView` is a Fluent Design styled list view control that inherits from `QListWidget`. It provides a vertically scrolling collection of items with custom item delegate painting, hover highlighting, selection indicators, and smooth scrolling via `FluScrollDelegate`. It automatically responds to theme changes.

## Usage

### Basic List

```cpp
#include "controls/FluListView.h"

// Create a list view and add string items
FluListView* listView = new FluListView;
listView->setFixedSize(350, 400);

listView->addItem("Kendall Collins");
listView->addItem("Henry Ross");
listView->addItem("Vance DeLeon");
listView->addItem("Victoria Burke");
listView->addItem("Amber Rodriguez");
listView->addItem("Amari Rivera");
listView->addItem("Jessie lrwin");
listView->addItem("Quinn Campbell");
listView->addItem("Olivia Wilson");
listView->addItem("Ana Bowman");
listView->addItem("Shawn Hughes");
listView->addItem("Oscar Ward");
listView->addItem("Madison Butler");
listView->addItem("Graham Barnes");
listView->addItem("Anthony lvanov");
listView->addItem("Michael peltier");
```

### Custom Widget Items

```cpp
// Use QListWidget API to add custom widget items
FluListView* listView = new FluListView;

QListWidgetItem* item = new QListWidgetItem;
listView->addItem(item);

QWidget* widget = new QWidget;
auto hLayout = new QHBoxLayout(widget);
hLayout->addWidget(new QLabel("Custom Item"));
hLayout->addWidget(new QPushButton("Action"));

item->setSizeHint(widget->sizeHint());
listView->setItemWidget(item, widget);
```

### Borderless Variant

```cpp
FluListView* listView = new FluListView;
listView->setNoBorder(true);  // Removes the border via QSS property selector
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluListView(QWidget* parent = nullptr)` | Creates a new FluListView. Automatically sets up the item delegate, scroll delegate, and theme connection. |

### Public Methods

| Method | Description |
|--------|-------------|
| `void setNoBorder(bool b)` | Sets the `noBorder` dynamic property, removing the border via QSS attribute selector `[noBorder=true]`. |

### QSS Properties (Q_PROPERTY)

| Property | Type | Description |
|----------|------|-------------|
| `backgroundColorEx` | `QColor` | Background color of list items |
| `hoverColorEx` | `QColor` | Hover highlight color for items |
| `indicatorColorEx` | `QColor` | Selection indicator color |
| `textColorEx` | `QColor` | Text color of list items |

### Public Slots

| Slot | Description |
|------|-------------|
| `void onThemeChanged()` | Reloads the QSS stylesheet for the current theme. Connected to `FluThemeUtils::themeChanged` automatically. |

### Inherited from QListWidget

All standard `QListWidget` methods are available: `addItem()`, `insertItem()`, `takeItem()`, `itemAt()`, `count()`, `setCurrentItem()`, `selectedItems()`, `setItemWidget()`, etc.

## Styling / QSS

The control loads `FluListView.qss` from the active theme directory. Light theme defaults:

```css
FluListView {
    background-color: rgb(243, 243, 243);
    border: 1px solid rgb(146, 146, 146);
    qproperty-backgroundColorEx: rgb(243, 243, 243);
    qproperty-hoverColorEx: rgb(234, 234, 234);
    qproperty-indicatorColorEx: rgb(0, 90, 158);
    qproperty-textColorEx: black;
}

FluListView[noBorder=true] {
    border: 1px solid transparent;
}
```

The custom item painting is handled by `FluListViewItemDelegate`, which reads the QSS properties for hover/selection/text colors.

## Notes

- The control automatically connects to `FluThemeUtils::themeChanged` and reloads QSS on theme switch — no manual connection needed.
- `FluScrollDelegate` is applied internally for smooth, Fluent-style scrollbar behavior.
- Item painting is fully handled by `FluListViewItemDelegate`; do not set a custom delegate unless you intend to override the Fluent styling entirely.
- The `noBorder` property uses Qt's dynamic property mechanism — after calling `setNoBorder(true)`, the QSS selector `FluListView[noBorder=true]` takes effect via `style()->polish()`.
