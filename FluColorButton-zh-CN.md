# FluColorButton

> **语言：** [English](FluColorButton) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

以色块为背景的按钮，点击打开颜色浮层/对话框进行修改。

继承：`FluColorButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluColorButton.h"

auto* w = new FluColorButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluColorButton(QColor backgroundColor, QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `QColor getBackgroundColor()` |

## 样式

`FluColorButton` 在构造与主题切换时自动加载 `FluColorButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluColorButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
