# FluVNavigationFlyIconTextItem

> **语言：** [English](FluVNavigationFlyIconTextItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

紧凑模式下弹出浮层面板而非直接切页的垂直导航条目。

继承：`FluVNavigationFlyIconTextItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluVNavigationFlyIconTextItem.h"

auto* w = new FluVNavigationFlyIconTextItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVNavigationFlyIconTextItem(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClicked(QString key)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setItemWidth(int width)` |
| `void setItemHeight(int height)` |
| `void setIconTextItems(std::vector<FluVNavigationIconTextItem*> items)` |
| `void adjustItemHeight()` |
| `void adjustItemWidth()` |

## 样式

`FluVNavigationFlyIconTextItem` 在构造与主题切换时自动加载 `FluVNavigationFlyIconTextItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVNavigationFlyIconTextItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
