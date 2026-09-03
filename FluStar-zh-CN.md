# FluStar

> **语言：** [English](FluStar) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluRatingControl` 使用的星形标签，可在空心/实心状态间切换。

继承：`FluStar` → `QLabel`。

## 用法

```cpp
#include "controls/FluStar.h"

auto* w = new FluStar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluStar(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setEmptyStar()` |
| `void setSolidStar()` |

## 样式

`FluStar` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluTriangle](FluTriangle-zh-CN)
