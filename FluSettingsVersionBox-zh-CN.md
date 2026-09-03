# FluSettingsVersionBox

> **语言：** [English](FluSettingsVersionBox) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

继承 `FluExpander` 的版本信息设置面板，展示应用/库版本详情。

继承：`FluSettingsVersionBox` → `FluExpander`。

## 用法

```cpp
#include "controls/FluSettingsVersionBox.h"

auto* w = new FluSettingsVersionBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSettingsVersionBox(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QLabel* getTitleLabel()` |
| `QLabel* getInfoLabel()` |
| `QLabel* getVersionLabel()` |
| `QLabel* getIconLabel()` |
| `void addVSplitLine()` |
| `void addWidget(QWidget* widget)` |

## 样式

`FluSettingsVersionBox` 在构造与主题切换时自动加载 `FluSettingsVersionBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSettingsVersionBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
