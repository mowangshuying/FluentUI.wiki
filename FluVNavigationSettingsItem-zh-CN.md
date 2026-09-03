# FluVNavigationSettingsItem

> **语言：** [English](FluVNavigationSettingsItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

固定在垂直导航栏底部的设置条目。

继承：`FluVNavigationSettingsItem` → `FluVNavigationItem`。

## 用法

```cpp
#include "controls/FluVNavigationSettingsItem.h"

auto* w = new FluVNavigationSettingsItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVNavigationSettingsItem(QIcon icon, QString text, QWidget* parent = nullptr)` | 构造函数。 |
| `FluVNavigationSettingsItem(FluAwesomeType awesomeType, QString text, QWidget* parent)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClicked()` |

### 公有槽
| 槽 |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setItemWidth(int width) override` |
| `void setItemHeight(int height) override` |
| `QLabel* getLabel()` |
| `void hideLabel()` |
| `void showLabel()` |
| `void updateAllItemsStyleSheet()` |
| `void updateItemsStyleSheet()` |
| `void updateSelected(bool b)` |
| `void clearAllItemsSelectState()` |

## 样式

`FluVNavigationSettingsItem` 在构造与主题切换时自动加载 `FluVNavigationSettingsItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVNavigationSettingsItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
