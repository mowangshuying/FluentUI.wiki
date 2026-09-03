# FluDotInfoBadge

> **语言：** [English](FluDotInfoBadge) | 简体中文

*分类：指示与状态 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

小圆点徽标，表示未读状态，通常叠加在控件角上。

继承：`FluDotInfoBadge` → `FluWidget`。

## 用法

```cpp
#include "controls/FluDotInfoBadge.h"

auto* w = new FluDotInfoBadge(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDotInfoBadge(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setTopRightMargin(int marginTop, int marginRight)` |
| `void moveTopRight()` |
| `static void setDotInfoBadge(QWidget* target, int marginTop, int marginRight)` |

## 样式

`FluDotInfoBadge` 在构造与主题切换时自动加载 `FluDotInfoBadge.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDotInfoBadge.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluInfoBadge](FluInfoBadge-zh-CN)
- [FluProgressBar](FluProgressBar-zh-CN)
- [FluProgressRing](FluProgressRing-zh-CN)
- [FluRatingControl](FluRatingControl-zh-CN)
