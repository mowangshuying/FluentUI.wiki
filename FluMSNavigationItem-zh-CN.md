# FluMSNavigationItem

> **语言：** [English](FluMSNavigationItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluMSNavigationView` 的导航条目（图标 + 文本），带选中态样式与点击切页行为。

继承：`FluMSNavigationItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluMSNavigationItem.h"

auto* w = new FluMSNavigationItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMSNavigationItem(QWidget* parent = nullptr)` | 构造函数。 |
| `FluMSNavigationItem(FluAwesomeType awesomeType, QString text, QString key, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onItemClicked()` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setAwesomeType(FluAwesomeType type)` |
| `FluAwesomeType getAwesomeType()` |
| `void setText(QString text)` |
| `QString getText()` |
| `void setKey(QString key)` |
| `QString getKey()` |
| `void setSelected(bool isSelected)` |
| `bool getSelected()` |
| `void setParentView(FluMSNavigationView* parentView)` |
| `FluMSNavigationView* getParentView()` |

## 样式

`FluMSNavigationItem` 在构造与主题切换时自动加载 `FluMSNavigationItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluMSNavigationItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
