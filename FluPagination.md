# FluPagination
> **Languages:** English | [简体中文](FluPagination-zh-CN)

## Overview

`FluPagination` is a Fluent Design styled pagination control that inherits from `QWidget`. It provides a page navigation bar with first/previous/numbered/next/last buttons. The control automatically calculates the total page count from the item count (10 items per page) and emits signals when the current page changes. It supports a configurable number of visible page buttons.

## Usage

### Basic Pagination

```cpp
#include "controls/FluPagination.h"

// Parameters: initialPage, visibleButtonCount, totalItemCount
// 5 visible page buttons, 200 total items (= 20 pages)
auto pagination = new FluPagination(1, 5, 200, this);
pagination->move(150, 200);

// Connect to page change signal
connect(pagination, &FluPagination::currentPageChange, this, [](int page) {
    qDebug() << "Current page:" << page;
});

// Connect to data request signal (emitted with page number and items-per-page)
connect(pagination, &FluPagination::requestPage, this, [](int page, int count) {
    qDebug() << "Request page" << page << "with" << count << "items per page";
    // Load data for the requested page...
});
```

### Different Button Counts

```cpp
// 3 visible page buttons, 200 items
auto pagination3 = new FluPagination(1, 3, 200, this);
pagination3->move(150, 200);

// 5 visible page buttons, 200 items
auto pagination5 = new FluPagination(1, 5, 200, this);
pagination5->move(150, 300);

// 7 visible page buttons, 200 items
auto pagination7 = new FluPagination(1, 7, 200, this);
pagination7->move(150, 400);
```

### Reacting to Page Requests

```cpp
auto pagination = new FluPagination(1, 5, 500, this);

connect(pagination, &FluPagination::requestPage, this, [this](int page, int count) {
    // page: 1-based page number
    // count: items per page (always 10)
    int offset = (page - 1) * count;
    loadItemsFromDatabase(offset, count);
});
```

## API

### Constructor

| Method | Description |
|--------|-------------|
| `FluPagination(int pageCurrent, int pageButtonCount, int itemCount, QWidget* parent = nullptr)` | Creates a new pagination control. `pageCurrent`: initial page (1-based). `pageButtonCount`: number of visible numbered buttons. `itemCount`: total number of items. The control calculates `m_pageCount = ceil(itemCount / 10)` and creates the button bar automatically. Fixed height: 40px, fixed width: 500px. |

### Constructor Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `pageCurrent` | `int` | The initial current page (1-based). |
| `pageButtonCount` | `int` | Number of visible page number buttons (e.g., 5 means buttons "1 2 3 4 5"). |
| `itemCount` | `int` | Total number of data items. Pages are calculated as `ceil(itemCount / 10)`. |

### Public Methods

| Method | Description |
|--------|-------------|
| `void updateByPageCurrent()` | Recalculates the visible page buttons based on the current page and total pages. Emits `requestPage` and `currentPageChange` signals. Called automatically when a button is clicked. |

### Signals

| Signal | Description |
|--------|-------------|
| `void currentPageChange(int currentPage)` | Emitted when the current page changes. `currentPage` is the new 1-based page number. |
| `void requestPage(int page, int count)` | Emitted when page navigation occurs. `page` is the requested page number, `count` is items per page (always 10). Use this to load data for the requested page. |

### Public Slots

| Slot | Description |
|------|-------------|
| `void onThemeChanged()` | Reloads the QSS stylesheet for the current theme. Automatically connected to `FluThemeUtils::themeChanged`. |

### Internal Components

The pagination bar consists of the following button types (implemented as `FluPaginationItem`, a `QPushButton` subclass):

| Button | Type | Label | Behavior |
|--------|------|-------|----------|
| First | `FluPaginationItemType::Begin` | `<<` | Jumps to page 1 |
| Previous | `FluPaginationItemType::Pre` | `<` | Decrements current page by 1 |
| Number 1-N | `FluPaginationItemType::Num` | page number | Jumps to the displayed page |
| Next | `FluPaginationItemType::Next` | `>` | Increments current page by 1 |
| Last | `FluPaginationItemType::End` | `>>` | Jumps to the last page |

## Styling / QSS

The control loads `FluPagination.qss` from the active theme directory. Light theme defaults:

```css
FluPagination {
    background-color: transparent;
    border: 1px solid transparent;
}
```

Individual page buttons are styled by `FluPaginationItem.qss`, which provides:
- Normal state: transparent background, gray text
- Hover state: subtle background highlight
- Checked state (current page): accent-colored background

## Notes

- **Items per page is fixed at 10.** The `m_itemPerPage` member is set to 10 in the constructor and cannot be changed through the public API.
- **Page count is calculated at construction time.** If the data set changes size, you must create a new `FluPagination` instance.
- **Fixed dimensions**: height is 40px, width is 500px. The layout uses stretch spacers on both sides to center the buttons.
- **Button count may be reduced** if `pageCount < pageButtonCount` (fewer pages than buttons).
- The numbered buttons slide as a window: when the current page is near the beginning, buttons show "1 2 3 4 5"; near the end they show the last N pages; in the middle they center around the current page.
- The `requestPage` signal is the primary integration point — connect it to your data source to load items for the requested page.
- `FluPaginationItem` uses a `checked` dynamic property for the active page button, toggled via `style()->polish()` for QSS attribute selectors.
