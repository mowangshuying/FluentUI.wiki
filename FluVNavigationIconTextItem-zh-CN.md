# FluVNavigationIconTextItem

> **语言：** [English](FluVNavigationIconTextItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

图标 + 文本的垂直导航条目，紧凑模式下折叠为纯图标。

继承：`FluVNavigationIconTextItem` → `FluVNavigationItem`。

## 用法

```cpp
#include "controls/FluVNavigationIconTextItem.h"

auto* w = new FluVNavigationIconTextItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVNavigationIconTextItem(QWidget *parent = nullptr)` | 构造函数。 |
| `FluVNavigationIconTextItem(QIcon icon, QString text, QWidget *parent = nullptr)` | 构造函数。 |
| `FluVNavigationIconTextItem(QIcon icon, QString text, QString key, QWidget *parent = nullptr)` | 构造函数。 |
| `FluVNavigationIconTextItem(FluAwesomeType awesomeType, QString text, QWidget *parent = nullptr)` | 构造函数。 |
| `FluVNavigationIconTextItem(FluAwesomeType awesomeType, QString text, QString key, QWidget *parent = nullptr)` | 构造函数。 |
| `FluVNavigationIconTextItem(QString text, QWidget *parent = nullptr)` | 构造函数。 |
| `FluVNavigationIconTextItem(QString text, QString key, QWidget *parent)` | 构造函数。 |
| `FluVNavigationIconTextItem(FluVNavigationIconTextItem *item, QWidget *parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClicked()` |

### 公有槽
| 槽 |
|---|
| `void onItemClicked()` |
| `push(item)` |
| `push(item)` |
| `top()` |
| `top()` |
| `onItemClicked()` |
| `pop()` |

### 公有方法
| 方法 |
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

## 样式

`FluVNavigationIconTextItem` 在构造与主题切换时自动加载 `FluVNavigationIconTextItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVNavigationIconTextItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
