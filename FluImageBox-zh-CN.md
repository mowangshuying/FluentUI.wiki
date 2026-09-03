# FluImageBox

> **语言：** [English](FluImageBox) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

图片展示控件，按比例缩放适配控件尺寸，带主题感知的占位处理。

继承：`FluImageBox` → `FluWidget`。

## 用法

```cpp
#include "controls/FluImageBox.h"

auto* w = new FluImageBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluImageBox(QWidget* parent = nullptr)` | 构造函数。 |
| `FluImageBox(QPixmap pixmap, QWidget* parent = nullptr)` | 构造函数。 |

## 样式

`FluImageBox` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
- [FluTriangle](FluTriangle-zh-CN)
