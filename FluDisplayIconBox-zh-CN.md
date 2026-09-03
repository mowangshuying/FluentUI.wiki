# FluDisplayIconBox

> **语言：** [English](FluDisplayIconBox) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

专用于展示单个图标（`FluAwesomeType` 或 emoji）的展示框变体，供图标 Gallery 页使用。

继承：`FluDisplayIconBox` → `FluWidget`。

## 用法

```cpp
#include "controls/FluDisplayIconBox.h"

auto* w = new FluDisplayIconBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDisplayIconBox(QWidget* parent = nullptr)` | 构造函数。 |
| `FluDisplayIconBox(FluAwesomeType type, QWidget* parent = nullptr)` | 构造函数。 |
| `FluDisplayIconBox(FluEmoijType type, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setSelected(bool isSelected)` |
| `FluAwesomeType getAwesomeType()` |
| `FluEmoijType getEmoijType()` |

## 样式

`FluDisplayIconBox` 在构造与主题切换时自动加载 `FluDisplayIconBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDisplayIconBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
