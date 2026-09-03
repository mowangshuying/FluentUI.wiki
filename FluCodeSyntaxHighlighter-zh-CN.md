# FluCodeSyntaxHighlighter

> **语言：** [English](FluCodeSyntaxHighlighter) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QSyntaxHighlighter` 实现，为纯文本代码视图应用随主题的着色。

继承：`FluCodeSyntaxHighlighter` → `QSyntaxHighlighter`。

## 用法

```cpp
#include "controls/FluCodeSyntaxHighlighter.h"

auto* w = new FluCodeSyntaxHighlighter(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluCodeSyntaxHighlighter(QTextDocument *parent = nullptr)` | 构造函数。 |

## 样式

`FluCodeSyntaxHighlighter` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
