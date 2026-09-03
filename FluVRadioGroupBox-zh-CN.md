# FluVRadioGroupBox

> **语言：** [English](FluVRadioGroupBox) | 简体中文

*分类：开关与选择 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

子单选按钮垂直排列的 `QGroupBox`，提供 Fluent 风格的纵向选项组。

继承：`FluVRadioGroupBox` → `QGroupBox`。

## 用法

```cpp
#include "controls/FluVRadioGroupBox.h"

auto* w = new FluVRadioGroupBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVRadioGroupBox(QWidget* parent = nullptr)` | 构造函数。 |
| `FluVRadioGroupBox(QString title, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addRadioButton(FluRadioButton* radioButton)` |

## 样式

`FluVRadioGroupBox` 在构造与主题切换时自动加载 `FluVRadioGroupBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVRadioGroupBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluCheckBox](FluCheckBox-zh-CN)
- [FluRadioButton](FluRadioButton-zh-CN)
- [FluToggleSwitch](FluToggleSwitch-zh-CN)
- [FluSegmented](FluSegmented-zh-CN)
- [FluSegmentedItem](FluSegmentedItem-zh-CN)
