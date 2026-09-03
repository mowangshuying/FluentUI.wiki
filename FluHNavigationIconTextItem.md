# FluHNavigationIconTextItem

> **Languages:** English | [简体中文](FluHNavigationIconTextItem-zh-CN)

*Category: Navigation · [Controls catalog](Guide-04-Controls)*

## Overview

A horizontal navigation item with icon + text; collapses to icon-only when the nav bar is narrowed.

Inherits: `FluHNavigationIconTextItem` → `FluHNavigationItem`.

## Usage

```cpp
#include "controls/FluHNavigationIconTextItem.h"

auto* w = new FluHNavigationIconTextItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluHNavigationIconTextItem(QWidget* parent = nullptr)` | Constructor. |
| `FluHNavigationIconTextItem(FluAwesomeType awesomeType, QString text, QWidget* parent = nullptr)` | Constructor. |
| `FluHNavigationIconTextItem(QString text, QWidget* parent = nullptr)` | Constructor. |
| `FluHNavigationIconTextItem(FluHNavigationIconTextItem* item)` | Constructor. |

### Signals
| Signal |
|---|
| `void itemClicked()` |

### Public Slots
| Slot |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |
| `void updateIconTheme()` |

### Public Methods
| Method |
|---|
| `void itemClone(FluHNavigationIconTextItem* item)` |
| `std::vector<FluHNavigationIconTextItem*> getItems()` |
| `void getAllItems(std::vector<FluHNavigationIconTextItem*>& totalItems)` |
| `std::vector<FluHNavigationIconTextItem*> getAllItems()` |
| `QWidget* getWrapWidget1()` |
| `QWidget* getWrapWidget2()` |
| `QPushButton* getIconButton()` |
| `QLabel* getLabel()` |
| `FluAwesomeType getAwesomeType()` |
| `QString getText()` |
| `bool getHideIcon()` |
| `void setHideIcon(bool isHideIcon)` |
| `bool parentIsFlyIconTextItem()` |
| `bool parentIsNavigationView()` |
| `void setParentIsFlyIconTextItem(bool isParent)` |
| `void setParentIsNavigationView(bool isParent)` |
| `void setParentFlyIconTextItem(FluHNavigationFlyIconTextItem* parentFlyIconTextItem)` |
| `FluHNavigationFlyIconTextItem* getParentFlyIconTextItem()` |
| `void addItem(FluHNavigationIconTextItem* item)` |
| `int calcItemW1Width() const` |
| `int calcItemWidth() const` |
| `int calcItemW2Height(FluHNavigationIconTextItem* item)` |
| `void adjustItemHeight(FluHNavigationIconTextItem* item)` |
| `void adjustItemWidth(FluHNavigationIconTextItem* item, int& maxWidth, int& callHierarchy)` |
| `void setItemFixedWidth(int maxWidth)` |
| `void setArrowButtonToChevronUp()` |
| `void setArrowButtonToChevronDown()` |
| `int getDepth()` |
| `FluHNavigationIconTextItem* getRootItem()` |
| `bool isLeaf() const` |
| `void expand()` |
| `void collapse()` |
| `void clearAllItemsSelectState()` |
| `void clearAllItemsSelectState(FluHNavigationIconTextItem* item)` |
| `void updateAllItemsStyleSheet()` |
| `void updateAllItemsStyleSheet(FluHNavigationIconTextItem* item)` |
| `void updateSelected(bool b)` |
| `QWidget* getVerticalIndicator()` |
| `void hideHorizontalIndicator()` |
| `void showHorizontalIndicator()` |
| `QSize sizeHint() const override` |

## Styling

`FluHNavigationIconTextItem` loads `FluHNavigationIconTextItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluHNavigationIconTextItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)
- [FluMSNavigationView](FluMSNavigationView)
- [FluMenuBar](FluMenuBar)
- [FluPMenuBar](FluPMenuBar)
