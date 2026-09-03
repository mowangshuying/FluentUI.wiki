# FluHNavigationSettingsItem

> **语言：** [English](FluHNavigationSettingsItem) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

固定在水平导航栏末端的设置条目。

继承：`FluHNavigationSettingsItem` → `FluHNavigationItem`。

## 用法

```cpp
#include "controls/FluHNavigationSettingsItem.h"

auto* w = new FluHNavigationSettingsItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHNavigationSettingsItem(QWidget* parent = nullptr)` | 构造函数。 |
| `FluHNavigationSettingsItem(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluHNavigationSettingsItem` 在构造与主题切换时自动加载 `FluHNavigationSettingsItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHNavigationSettingsItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
