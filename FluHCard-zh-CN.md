# FluHCard

> **语言：** [English](FluHCard) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

水平卡片控件（图标 + 标题 + 正文），基于 `FluWidget`，以 key 标识。

继承：`FluHCard` → `FluWidget`。

## 用法

```cpp
#include "controls/FluHCard.h"

auto* w = new FluHCard(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluHCard(QWidget* parent = nullptr)` | 构造函数。 |
| `FluHCard(QPixmap icon, QString titleText, QString contextText, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked(QString key)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setKey(QString key)` |
| `QString getKey()` |

## 样式

`FluHCard` 在构造与主题切换时自动加载 `FluHCard.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHCard.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
