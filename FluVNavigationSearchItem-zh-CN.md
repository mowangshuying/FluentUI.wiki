# FluVNavigationSearchItem

> **语言：** [English](FluVNavigationSearchItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

内嵌于垂直导航栏的搜索框条目。

继承：`FluVNavigationSearchItem` → `FluVNavigationItem`。

## 用法

```cpp
#include "controls/FluVNavigationSearchItem.h"

auto* w = new FluVNavigationSearchItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVNavigationSearchItem(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void itemClicked()` |
| `void currentTextChanged(QString text)` |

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
| `void hideSearchButton()` |
| `void hideSearchEdit()` |
| `void updateSearchKeys(std::vector<QString> keys)` |

## 样式

`FluVNavigationSearchItem` 在构造与主题切换时自动加载 `FluVNavigationSearchItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVNavigationSearchItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
