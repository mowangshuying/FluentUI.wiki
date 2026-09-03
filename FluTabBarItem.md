# FluTabBarItem

> **Languages:** English | [简体中文](FluTabBarItem-zh-CN)

*Category: Data & Collection · [Controls catalog](Guide-04-Controls)*

## Overview

A single tab header item with title, close button and `tabWidth`/`pressed` properties; selection is animated by the parent `FluTabBar`.

Inherits: `FluTabBarItem` → `FluWidget`.

## Usage

```cpp
#include "controls/FluTabBarItem.h"

auto* w = new FluTabBarItem(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluTabBarItem(QWidget* parent = nullptr)` | Constructor. |

### Properties
| Property | Type | Read | Write | Notify |
|---|---|---|---|---|
| `tabWidth` | `int` | `tabWidth` | `setTabWidth` | `` |
| `pressed` | `bool` | `getPressed` | `setPressed` | `` |

### Signals
| Signal |
|---|
| `void clicked()` |
| `void sizeChanged()` |
| `void clickedCloseButton(FluTabBarItem* item)` |
| `void visualStateChanged()` |

### Public Slots
| Slot |
|---|
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setSelected(bool isSel)` |
| `bool getSelected()` |
| `void setText(QString text)` |
| `QString getText()` |
| `int getWidgetWidth()` |
| `void adjustWidgetSize()` |
| `bool getPressed() const` |
| `void setPressed(bool p)` |
| `int tabWidth()` |
| `void setTabWidth(int w)` |

## Styling

`FluTabBarItem` loads `FluTabBarItem.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluTabBarItem.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluListView](FluListView)
- [FluListViewItem](FluListViewItem)
- [FluListViewItemDelegate](FluListViewItemDelegate)
- [FluTableView](FluTableView)
- [FluTableItemDelegate](FluTableItemDelegate)
