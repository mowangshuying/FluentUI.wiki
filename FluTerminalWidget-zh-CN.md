# FluTerminalWidget

> **语言：** [English](FluTerminalWidget) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QTextEdit` 的终端风格控件，等宽渲染并处理按键，用于控制台式输出。

继承：`FluTerminalWidget` → `QTextEdit`。

## 用法

```cpp
#include "controls/FluTerminalWidget.h"

auto* w = new FluTerminalWidget(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTerminalWidget()` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onReadyReadStandardOutput()` |
| `void onReadyReadStandardError()` |

## 样式

`FluTerminalWidget` 在构造与主题切换时自动加载 `FluTerminalWidget.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTerminalWidget.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluStar](FluStar-zh-CN)
- [FluTriangle](FluTriangle-zh-CN)
