# FluTableView
> **Languages:** English | [简体中文](FluTableView-zh-CN)

## Overview

`FluTableView` is a Fluent Design styled table view control that inherits from `QTableWidget`. It provides a flexible way to display data in rows and columns with custom item delegate painting, hover/press row highlighting, read-only column support, and smooth scrolling. The control automatically configures row-based selection, alternating row colors, and Fluent-style headers.

## Usage

### Basic Table

```cpp
#include "controls/FluTableView.h"

auto tableView = new FluTableView(this);
tableView->setWordWrap(false);
tableView->setColumnCount(3);

// Set up headers
QStringList header;
header << "index" << "time" << "content";
tableView->setHorizontalHeaderLabels(header);

// Configure column widths
tableView->horizontalHeader()->setSectionResizeMode(QHeaderView::Fixed);
tableView->setColumnWidth(0, 60);
tableView->setColumnWidth(1, 200);
tableView->horizontalHeader()->setSectionResizeMode(2, QHeaderView::Stretch);

// Hide vertical header, enable alternating colors
tableView->setAlternatingRowColors(true);
tableView->verticalHeader()->setVisible(false);

// Set column 0 as read-only (non-editable)
tableView->setReadOnlySet({0});

// Insert 100 rows of data
for (int i = 0; i < 100; i++)
{
    int nRowCount = tableView->rowCount();
    tableView->insertRow(nRowCount);

    auto item1 = new QTableWidgetItem(QString::asprintf("%d", i + 1));
    tableView->setItem(i, 0, item1);

    auto item2 = new QTableWidgetItem(QString::asprintf("2024/10/14 06:28"));
    tableView->setItem(i, 1, item2);

    auto item3 = new QTableWidgetItem(QString::asprintf("just a row test data"));
    tableView->setItem(i, 2, item3);
}
```

### Read-Only Columns

```cpp
// Mark columns 0 and 1 as read-only (cells cannot enter edit mode)
tableView->setReadOnlySet({0, 1});

// Check if a column is read-only
bool readOnly = tableView->judgeReadOnlyCol(0);  // true
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluTableView(QWidget* parent = nullptr)` | Creates a new FluTableView. Automatically sets up: mouse tracking, alternating row colors, row-based selection, item delegate, scroll delegate, grid hidden, and theme connection. Default row height: 38px. |

### Public Methods

| Method | Description |
|--------|-------------|
| `void setCurrentCell(int row, int column)` | Sets the current cell, overriding `QTableWidget::setCurrentCell`. |
| `void setCurrentCell(int row, int column, QItemSelectionModel::SelectionFlags command)` | Sets the current cell with selection flags. |
| `void setHoverRow(int row)` | Sets the currently hovered row for highlight painting (pass -1 to clear). |
| `void setPressedRow(int row)` | Sets the currently pressed row for highlight painting. |
| `void setSelectedRows(std::list<QModelIndex> indexList)` | Sets the list of selected row model indices for delegate painting. |
| `std::set<int> getReadOnlySet()` | Returns the set of column indices that are read-only. |
| `bool judgeReadOnlyCol(int col)` | Returns `true` if the given column index is in the read-only set. |
| `void setReadOnlySet(std::set<int> readOnlySet)` | Sets the column indices that should be treated as read-only. |
| `void setItemDelegate(FluTableItemDelegate* delegate)` | Replaces the item delegate. Note: resets the Qt view delegate to `m_tableItemDelegate` first. |
| `void selectRow(int row)` | Selects the given row and updates the selected-rows list for the delegate. |
| `void clearSelection()` | Clears the selection and updates the selected-rows list. |
| `void setCurrentIndex(QModelIndex index)` | Sets the current model index and updates the selected-rows list. |
| `void updateSelectedRows()` | Synchronizes the delegate's selected-rows list from the current Qt selection. |

### Public Slots

| Slot | Description |
|------|-------------|
| `void onThemeChanged()` | Reloads the QSS stylesheet for the current theme. |

### Inherited from QTableWidget / QTableView

All standard `QTableWidget` and `QTableView` methods are available: `setColumnCount()`, `setRowCount()`, `insertRow()`, `setItem()`, `setHorizontalHeaderLabels()`, `horizontalHeader()`, `verticalHeader()`, `setSelectionBehavior()`, etc.

## Styling / QSS

The control loads `FluTableView.qss` from the active theme directory. Light theme defaults:

```css
QTableView {
    background: rgb(249, 249, 249);
    outline: none;
    border: 1px solid rgb(200, 200, 200);
    border-right: 0px;
    selection-background-color: rgb(249, 249, 249);
    alternate-background-color: rgb(249, 249, 249);
}

QTableView::item {
    background: transparent;
    border-right: 1px solid rgb(200, 200, 200);
    border-bottom: 1px solid rgb(200, 200, 200);
    padding-left: 16px;
    padding-right: 16px;
    height: 35px;
}

QHeaderView::section {
    background-color: transparent;
    color: black;
    padding-left: 5px;
    padding-right: 5px;
    border: 1px solid rgb(200, 200, 200);
}
```

Custom row hover/press/selection painting is handled by `FluTableItemDelegate`, not by QSS.

## Notes

- `setShowGrid(false)` is called in the constructor; grid lines are drawn by the item delegate instead.
- `setSelectionBehavior(QTableWidget::SelectRows)` is set by default — the table selects entire rows.
- Default vertical header section size is 38px; default header resize mode is `QHeaderView::Stretch`.
- `setMouseTracking(true)` is enabled so hover highlights work without clicking.
- The read-only column feature (`setReadOnlySet`) marks specific columns as non-editable at the delegate level.
- `FluScrollDelegate` is applied internally for smooth, Fluent-style scrollbar behavior.
- On `leaveEvent`, `setHoverRow(-1)` is called automatically to clear the hover highlight.
