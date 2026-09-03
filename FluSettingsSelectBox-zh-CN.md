# FluSettingsSelectBox

> **语言：** [English](FluSettingsSelectBox) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

内嵌 `FluComboBox` 选择器的设置行（`getComboBox()`），由图标驱动。

继承：`FluSettingsSelectBox` → `FluWidget`。

## 用法

```cpp
#include "controls/FluSettingsSelectBox.h"

auto* w = new FluSettingsSelectBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSettingsSelectBox(QWidget* parent = nullptr)` | 构造函数。 |
| `FluSettingsSelectBox(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `FluComboBox* getComboBox()` |
| `void setIcon(QIcon icon)` |
| `void setIcon(FluAwesomeType awesomeType)` |
| `void setTitleInfo(QString title, QString info)` |
| `void hideInfoLabel()` |

## 样式

`FluSettingsSelectBox` 在构造与主题切换时自动加载 `FluSettingsSelectBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSettingsSelectBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
