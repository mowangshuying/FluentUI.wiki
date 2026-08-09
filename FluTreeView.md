# FluTreeView
> **Languages:** English | [简体中文](FluTreeView-zh-CN)

## Overview

`FluTreeView` is a Fluent Design styled tree view control that inherits from `QTreeWidget`. It provides a hierarchical list pattern with expanding and collapsing nodes that contain nested items. It features custom item delegate painting, tri-state checkbox support, branch drawing, and smooth scrolling. The control automatically responds to theme changes.

## Usage

### Basic Tree with Checkable Items

```cpp
#include "controls/FluTreeView.h"

auto treeView = new FluTreeView;
treeView->setHeaderHidden(true);
treeView->setColumnCount(1);

// Create a parent item with checkable flag
auto workDocumentsItem = new QTreeWidgetItem({"Work Documents"});
workDocumentsItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
workDocumentsItem->setCheckState(0, Qt::Unchecked);

// Create child items
auto specItem = new QTreeWidgetItem({"XYZ Functional Spec"});
specItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
specItem->setCheckState(0, Qt::Unchecked);

auto scheduleItem = new QTreeWidgetItem({"Feature Schedule"});
scheduleItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
scheduleItem->setCheckState(0, Qt::Unchecked);

auto planItem = new QTreeWidgetItem({"Overall Project Plan"});
planItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
planItem->setCheckState(0, Qt::Unchecked);

// Build hierarchy
workDocumentsItem->addChild(specItem);
workDocumentsItem->addChild(scheduleItem);
workDocumentsItem->addChild(planItem);

treeView->addTopLevelItem(workDocumentsItem);
treeView->setFixedWidth(400);
```

### Multi-Level Tree with Drag and Drop

```cpp
auto treeView = new FluTreeView;
treeView->setHeaderHidden(true);
treeView->setColumnCount(1);

// Top-level: Personal Documents
auto personalItem = new QTreeWidgetItem({"Personal Documents"});
personalItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
personalItem->setCheckState(0, Qt::Unchecked);

// Second level
auto homeItem = new QTreeWidgetItem({"Contractor Contact Info"});
homeItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
homeItem->setCheckState(0, Qt::Unchecked);

// Third level (nested)
auto paintItem = new QTreeWidgetItem({"Paint Color Scheme"});
paintItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
paintItem->setCheckState(0, Qt::Unchecked);

homeItem->addChild(paintItem);
personalItem->addChild(homeItem);
treeView->addTopLevelItem(personalItem);

// Enable drag and drop
treeView->setDragEnabled(true);
treeView->setAcceptDrops(true);
treeView->setDragDropMode(QAbstractItemView::InternalMove);
```

### Customizing Colors

```cpp
treeView->setIndicatorColorEx(QColor(0, 90, 158));
treeView->setBackgroundColorEx(QColor(243, 243, 243));
treeView->setTextColorEx(QColor(Qt::black));
treeView->setCheckedBrushColorEx(QColor(0, 90, 158));
treeView->setCheckedPenColorEx(QColor(0, 90, 158));
treeView->setUnCheckedBrushColorEx(QColor(243, 243, 243));
treeView->setUnCheckedPenColorEx(QColor(0, 0, 0, 128));
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluTreeView(QWidget* parent = nullptr)` | Creates a new FluTreeView. Automatically sets up the item delegate, scroll delegate, icon size (16x16), header alignment, and theme connection. |

### QSS Properties (Q_PROPERTY)

| Property | Type | Description |
|----------|------|-------------|
| `indicatorColorEx` | `QColor` | Selection indicator / branch indicator color |
| `backgroundColorEx` | `QColor` | Item background color (used in hover/selection painting) |
| `textColorEx` | `QColor` | Item text color |
| `unCheckedPenColorEx` | `QColor` | Checkbox border color when unchecked |
| `unCheckedBrushColorEx` | `QColor` | Checkbox fill color when unchecked |
| `checkedPenColorEx` | `QColor` | Checkbox border color when checked |
| `checkedBrushColorEx` | `QColor` | Checkbox fill color when checked |

### Public Methods

| Method | Description |
|--------|-------------|
| `void drawBranches(QPainter* painter, const QRect& rect, const QModelIndex& index) const` | Custom branch drawing with a 16px horizontal offset. |

### Public Slots

| Slot | Description |
|------|-------------|
| `void onThemeChanged()` | Reloads the QSS stylesheet for the current theme. |

### Inherited from QTreeWidget

All standard `QTreeWidget` methods are available: `addTopLevelItem()`, `insertTopLevelItem()`, `topLevelItem()`, `topLevelItemCount()`, `setHeaderHidden()`, `expandAll()`, `collapseAll()`, `setColumnCount()`, etc.

`QTreeWidgetItem` API: `addChild()`, `setFlags()`, `setCheckState()`, `setText()`, `setIcon()`, `setExpanded()`, etc.

## Styling / QSS

The control loads `FluTreeView.qss` from the active theme directory. Light theme defaults:

```css
FluTreeView {
    background-color: rgb(243, 243, 243);
    border: 1px solid rgb(229, 229, 229);
    qproperty-indicatorColorEx: rgb(0, 90, 158);
    qproperty-backgroundColorEx: rgba(0, 0, 0, 0.078);
    qproperty-textColorEx: black;
    qproperty-unCheckedPenColorEx: rgba(0, 0, 0, 0.5);
    qproperty-unCheckedBrushColorEx: rgb(243, 243, 243);
    qproperty-checkedPenColorEx: rgb(0, 90, 158);
    qproperty-checkedBrushColorEx: rgb(0, 90, 158);
    outline: none;
}

FluTreeView::item {
    color: black;
    background-color: transparent;
    height: 36px;
    border-radius: 4px;
    margin-top: 4px;
    padding-left: 24px;
}

FluTreeView::indicator {
    width: 18px;
    height: 18px;
    border-radius: 5px;
    border: none;
    background-color: transparent;
}

/* Branch images differ by theme */
QTreeView::branch:closed:has-children {
    image: url("../res/ControlResImages/ChevronRight-Light.png");
}
QTreeView::branch:open:has-children {
    image: url("../res/ControlResImages/ChevronDown-Light.png");
}
```

Custom item painting (hover, selection, checkbox) is handled by `FluTreeViewItemDelegate`.

## Notes

- The control automatically connects to `FluThemeUtils::themeChanged` — no manual connection needed.
- Use `Qt::ItemIsAutoTristate` flag on parent items to get automatic tri-state checkbox behavior (parent reflects children's check states).
- `setIconSize(QSize(16, 16))` is set in the constructor. Override with `setIconSize()` if needed.
- Branch images (chevron icons) are theme-specific and loaded from `res/ControlResImages/`.
- `drawBranches()` applies a 16px offset before delegating to `QTreeWidget::drawBranches()`.
- Drag-and-drop can be enabled by setting `setDragEnabled(true)`, `setAcceptDrops(true)`, and `setDragDropMode(QAbstractItemView::InternalMove)`.
- `FluScrollDelegate` is applied internally for smooth, Fluent-style scrollbar behavior.
