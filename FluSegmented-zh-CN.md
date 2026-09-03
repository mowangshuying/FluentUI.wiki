# FluSegmented

> **语言：** [English](FluSegmented) | 简体中文

*分类：开关与选择 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

WinUI 分段控件容器。添加 `FluSegmentedItem` 条目，任一时刻仅一项选中，选中指示器在条目间滑动。

继承：`FluSegmented` → `FluWidget`。

## 用法

```cpp
#include "controls/FluSegmented.h"

auto* w = new FluSegmented(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSegmented(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onItemClicked(FluSegmentedItem* item)` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setCurrentItem(FluSegmentedItem* item)` |
| `void setCurrentItem(QString text)` |
| `FluSegmentedItem getCurrentItem()` |
| `void addWidget(FluSegmentedItem* item)` |
| `void insertWidget(int index, FluSegmentedItem* item)` |

## 样式

`FluSegmented` 在构造与主题切换时自动加载 `FluSegmented.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSegmented.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluCheckBox](FluCheckBox-zh-CN)
- [FluRadioButton](FluRadioButton-zh-CN)
- [FluToggleSwitch](FluToggleSwitch-zh-CN)
- [FluSegmentedItem](FluSegmentedItem-zh-CN)
- [FluComboBox](FluComboBox-zh-CN)
