# FluMSWindow

> **语言：** [English](FluMSWindow) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

Microsoft Store 风格完整窗口：`FluFrameLessWidget` 外观 + `FluMSNavigationView` 外壳，`addWidget()` 注册导航页面。

继承：`FluMSWindow` → `FluFrameLessWidget`。

## 用法

```cpp
#include "controls/FluMSWindow.h"

auto* w = new FluMSWindow(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMSWindow(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addWidget(FluAwesomeType awesomeType, QString text, QString key, QWidget* page, FluMSNavigationItemPosition position)` |

## 样式

`FluMSWindow` 在构造与主题切换时自动加载 `FluMSWindow.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluMSWindow.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)
- [FluWindowKitWidget](FluWindowKitWidget-zh-CN)
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN)
- [FluWindowKitTitleBar](FluWindowKitTitleBar-zh-CN)
