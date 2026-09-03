# FluScintilla

> **语言：** [English](FluScintilla) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 QScintilla（`QsciScintilla`）的代码编辑器，词法配色随主题同步，供 `FluCodeBox` 使用。

继承：`FluScintilla` → `QsciScintilla`。

## 用法

```cpp
#include "controls/FluScintilla.h"

auto* w = new FluScintilla(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluScintilla(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluScintilla` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
- [FluTriangle](FluTriangle-zh-CN)
