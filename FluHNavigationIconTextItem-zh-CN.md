# FluHNavigationIconTextItem

> **语言：** [English](FluHNavigationIconTextItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

图标 + 文本的水平导航条目，导航栏收窄时折叠为纯图标。

继承：`FluHNavigationIconTextItem` → `FluHNavigationItem`。

## 用法

```cpp
#include "controls/FluHNavigationIconTextItem.h"

auto* w = new FluHNavigationIconTextItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationIconTextItem(QWidget* parent = nullptr)` | 构造函数。 |
| `FluHNavigationIconTextItem(FluAwesomeType awesomeType, QString text, QWidget* parent = nullptr)` | 构造函数。 |
| `FluHNavigationIconTextItem(QString text, QWidget* parent = nullptr)` | 构造函数。 |
| `FluHNavigationIconTextItem(FluHNavigationIconTextItem* item)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClicked()` |

### 公有槽
| 槽 |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |
| `void updateIconTheme()` |

### 公有方法
| 方法 |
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

## 样式

`FluHNavigationIconTextItem` 在构造与主题切换时自动加载 `FluHNavigationIconTextItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHNavigationIconTextItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
