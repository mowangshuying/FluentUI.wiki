# FluSegmentedItem

> **语言：** [English](FluSegmentedItem) | 简体中文

*分类：开关与选择 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluSegmented` 的单个条目，本质为 `QPushButton`，支持图标/文本与选中态样式。

继承：`FluSegmentedItem` → `QPushButton`。

## 用法

```cpp
#include "controls/FluSegmentedItem.h"

auto* w = new FluSegmentedItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSegmentedItem(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void ItemClicked(FluSegmentedItem* item)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluSegmentedItem` 在构造与主题切换时自动加载 `FluSegmentedItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSegmentedItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluCheckBox](FluCheckBox-zh-CN)
- [FluRadioButton](FluRadioButton-zh-CN)
- [FluToggleSwitch](FluToggleSwitch-zh-CN)
- [FluSegmented](FluSegmented-zh-CN)
- [FluComboBox](FluComboBox-zh-CN)
