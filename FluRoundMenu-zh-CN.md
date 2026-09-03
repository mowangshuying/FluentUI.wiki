# FluRoundMenu

> **语言：** [English](FluRoundMenu) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QMenu` 的圆角弹出菜单，通过 `FluMenuAniMgr` 支持子菜单展开/收起动画与自定义条目委托。

继承：`FluRoundMenu` → `QMenu`。

## 用法

```cpp
#include "controls/FluRoundMenu.h"

auto* w = new FluRoundMenu(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluRoundMenu(QWidget* parent = nullptr)` | 构造函数。 |
| `FluRoundMenu(QString title, FluAwesomeType iconType = FluAwesomeType::None, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void closed()` |

### 公有槽
| 槽 |
|---|
| `void onShowMenuTimeOut()` |
| `void onItemClicked(QListWidgetItem* item)` |
| `void onItemEntered(QListWidgetItem* item)` |
| `void onActionChanged()` |
| `void onShowSubMenu(QListWidgetItem* item)` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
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

## 样式

`FluRoundMenu` 在构造与主题切换时自动加载 `FluRoundMenu.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluRoundMenu.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluRoundMenuView](FluRoundMenuView-zh-CN)
- [FluToolTip](FluToolTip-zh-CN)
