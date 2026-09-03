# FluHRadioGroupBox

> **语言：** [English](FluHRadioGroupBox) | 简体中文

*分类：开关与选择 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

子单选按钮水平排列的 `QGroupBox`，提供 Fluent 风格的横向选项组。

继承：`FluHRadioGroupBox` → `QGroupBox`。

## 用法

```cpp
#include "controls/FluHRadioGroupBox.h"

auto* w = new FluHRadioGroupBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHRadioGroupBox(QWidget* parent = nullptr)` | 构造函数。 |
| `FluHRadioGroupBox(QString title, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void addRadioButton(FluRadioButton* radioButton)` |

## 样式

`FluHRadioGroupBox` 在构造与主题切换时自动加载 `FluHRadioGroupBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHRadioGroupBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluCheckBox](FluCheckBox-zh-CN)
- [FluRadioButton](FluRadioButton-zh-CN)
- [FluToggleSwitch](FluToggleSwitch-zh-CN)
- [FluSegmented](FluSegmented-zh-CN)
- [FluSegmentedItem](FluSegmentedItem-zh-CN)
