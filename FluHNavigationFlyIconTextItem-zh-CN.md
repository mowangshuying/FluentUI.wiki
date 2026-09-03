# FluHNavigationFlyIconTextItem

> **语言：** [English](FluHNavigationFlyIconTextItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

弹出浮层面板（图标 + 文本列表）而非直接切页的水平导航条目。

继承：`FluHNavigationFlyIconTextItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluHNavigationFlyIconTextItem.h"

auto* w = new FluHNavigationFlyIconTextItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationFlyIconTextItem(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClose()` |
| `void itemSelected(QString key)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setIconTextItems(std::vector<FluHNavigationIconTextItem*> items, int parentWidth = 0)` |
| `void adjustItemWidth(int minWidth = 0)` |
| `void adjustItemHeight()` |
| `QVBoxLayout* getMainLayout()` |
| `FluVScrollView* getVScrollView()` |
| `void clearAllItemsSelectState()` |
| `void updateAllItemsStyleSheet()` |
| `void setNavView(FluHNavigationView* view)` |
| `FluHNavigationView* getNavView()` |
| `void getCloseByClickedItem(bool b)` |
| `bool setCloseByClickedItem()` |
| `emit itemClose()` |

## 样式

`FluHNavigationFlyIconTextItem` 在构造与主题切换时自动加载 `FluHNavigationFlyIconTextItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHNavigationFlyIconTextItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
