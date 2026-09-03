# FluRoundMenu

> **Languages:** English | [简体中文](FluRoundMenu-zh-CN)

*Category: Flyout & Popup · [Controls catalog](Guide-04-Controls)*

## Overview

A rounded-corner popup menu built on `QMenu`, supporting submenu open/close animations via `FluMenuAniMgr` and custom item delegates.

Inherits: `FluRoundMenu` → `QMenu`.

## Usage

```cpp
#include "controls/FluRoundMenu.h"

auto* w = new FluRoundMenu(this);
```

## API
### Constructors
| Signature | Description |
|---|---|
| `FluRoundMenu(QWidget* parent = nullptr)` | Constructor. |
| `FluRoundMenu(QString title, FluAwesomeType iconType = FluAwesomeType::None, QWidget* parent = nullptr)` | Constructor. |

### Signals
| Signal |
|---|
| `void closed()` |

### Public Slots
| Slot |
|---|
| `void onShowMenuTimeOut()` |
| `void onItemClicked(QListWidgetItem* item)` |
| `void onItemEntered(QListWidgetItem* item)` |
| `void onActionChanged()` |
| `void onShowSubMenu(QListWidgetItem* item)` |
| `void onThemeChanged()` |

### Public Methods
| Method |
|---|
| `void setMaxVisibleItems(int num)` |
| `void setItemHeight(int height)` |
| `FluRoundMenuView* getView()` |
| `void setParentMenu(FluRoundMenu* menu, QListWidgetItem* item)` |
| `void adjustSize()` |
| `QPixmap getIcon()` |
| `void setIcon(QPixmap icon)` |
| `QString getTitle()` |
| `void setTitle(QString title)` |
| `QAction* menuAction()` |
| `void clear()` |
| `void addAction(QAction* action)` |
| `QListWidgetItem* createActionItem(QAction* action, QAction* preAction = nullptr)` |
| `int adjustItemText(QListWidgetItem* item, QAction* action)` |
| `int calcShortcutWidth()` |
| `QIcon makeItemIcon(QAction* action)` |
| `QIcon makeItemIcon(FluRoundMenu* menu)` |
| `bool hasMenuItemIcon()` |
| `QList<QAction*> actions() const` |
| `void insertAction(QAction* before, QAction* action)` |
| `void addActions(const QList<QAction*> actions)` |
| `void insertActions(QAction* before, const QList<QAction*>& actions)` |
| `void removeAction(QAction* action)` |
| `void setDefaultAction(QAction* action)` |
| `void setDefaultAction(int index)` |
| `void setDefaultAction(QString text)` |
| `void addMenu(FluRoundMenu* menu)` |
| `void insertMenu(QAction* before, FluRoundMenu* menu)` |
| `FluSubMenuItemWidget* createSubMenuItem(FluRoundMenu* menu)` |
| `void addSeparator()` |
| `void hideMenu(bool isHideBySystem = false)` |
| `void closeParentMenu()` |
| `QList<QAction*> getMenuActions()` |
| `void adjustPosition()` |
| `void exec(QPoint pos, bool isAni = true, FluMenuAniType aniType = FluMenuAniType::dropDown)` |

## Styling

`FluRoundMenu` loads `FluRoundMenu.qss` automatically on construction and on theme change. The stylesheets live in `stylesheet/{light,dark,atomOneDark}/FluRoundMenu.qss`. Theme switching is driven by `FluThemeUtils::setTheme()` → `themeChanged`.

## See also

- [Controls catalog](Guide-04-Controls)
- [FluVFlyout](FluVFlyout)
- [FluMenu](FluMenu)
- [FluPMenu](FluPMenu)
- [FluRoundMenuView](FluRoundMenuView)
- [FluToolTip](FluToolTip)
