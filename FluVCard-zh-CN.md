# FluVCard

> **语言：** [English](FluVCard) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

垂直卡片控件（图标在上，标题/正文在下），基于 `FluWidget`。

继承：`FluVCard` → `FluWidget`。

## 用法

```cpp
#include "controls/FluVCard.h"

auto* w = new FluVCard(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluVCard(QWidget* parent = nullptr)` | 构造函数。 |
| `FluVCard(QPixmap icon, QString titleText, QString contextText, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setIcon(QPixmap icon)` |

## 样式

`FluVCard` 在构造与主题切换时自动加载 `FluVCard.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluVCard.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
