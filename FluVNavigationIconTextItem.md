# FluVNavigationIconTextItem

> **Languages:** English | [简体中文](FluVNavigationIconTextItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A vertical navigation item with icon + text; collapses to icon-only in compact mode.

Inherits: `FluVNavigationIconTextItem` → `FluVNavigationItem`.

## Usage

```cpp
#include "controls/FluVNavigationIconTextItem.h"

auto* w = new FluVNavigationIconTextItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluVNavigationIconTextItem(QWidget *parent = nullptr)` | Constructor. |
| `FluVNavigationIconTextItem(QIcon icon, QString text, QWidget *parent = nullptr)` | Constructor. |
| `FluVNavigationIconTextItem(QIcon icon, QString text, QString key, QWidget *parent = nullptr)` | Constructor. |
| `FluVNavigationIconTextItem(FluAwesomeType awesomeType, QString text, QWidget *parent = nullptr)` | Constructor. |
| `FluVNavigationIconTextItem(FluAwesomeType awesomeType, QString text, QString key, QWidget *parent = nullptr)` | Constructor. |
| `FluVNavigationIconTextItem(QString text, QWidget *parent = nullptr)` | Constructor. |
| `FluVNavigationIconTextItem(QString text, QString key, QWidget *parent)` | Constructor. |
| `FluVNavigationIconTextItem(FluVNavigationIconTextItem *item, QWidget *parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void itemClicked()` |

### Public Slots
| Slot |
|---|
| `void onItemClicked()` |
| `push(item)` |
| `push(item)` |
| `top()` |
| `top()` |
| `onItemClicked()` |
| `pop()` |

### Public Methods
| Method |
|---|
| `void itemClone(FluVNavigationIconTextItem *item)` |
| `hide()` |
| `hide()` |
| `show()` |
| `show()` |
| `void setItemWidth(int width)` |
| `void setItemHeight(int height)` |
| `std::vector<FluVNavigationIconTextItem *> getItems()` |
| `void getAllItems(std::vector<FluVNavigationIconTextItem *> &totalItems)` |
| `std::vector<FluVNavigationIconTextItem *> getAllItems()` |
| `void addItem(FluVNavigationIconTextItem *item)` |
| `int calcItemW1Width()` |
| `int calcItemWidth()` |
| `int calcItemW2Height(FluVNavigationIconTextItem *item)` |
| `void adjustItemWidth()` |
| `void adjustItemWidth(FluVNavigationIconTextItem *item)` |
| `void adjustItemHeight(FluVNavigationIconTextItem *item)` |
| `void adjustFlyItemHeight(FluVNavigationFlyIconTextItem *flyItem)` |
| `void adjustFlyItemWidth(FluVNavigationFlyIconTextItem *flyItem)` |
| `int getDepth()` |
| `void updateDepth(FluVNavigationIconTextItem *item)` |
| `getRootItem()` |
| `getRootItem()` |
| `clearItemsSelectState(rootItem)` |
| `void clearItemsSelectState(FluVNavigationIconTextItem *item)` |
| `getRootItem()` |
| `updateItemsStyleSheet(rootItem)` |
| `void updateItemsStyleSheet(FluVNavigationIconTextItem *item)` |
| `void updateSelected(bool b)` |
| `void enableThisItem(bool b)` |
| `empty()` |
| `initFrom(this)` |
| `QPainter painter(this)` |
| `drawPrimitive(QStyle::PE_Widget, &opt, &painter, this)` |

## Styling

`FluVNavigationIconTextItem` loads `FluVNavigationIconTextItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluVNavigationIconTextItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
