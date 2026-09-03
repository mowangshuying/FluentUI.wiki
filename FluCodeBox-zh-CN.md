# FluCodeBox

> **语言：** [English](FluCodeBox) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

只读代码展示控件（基于 `FluScintilla`），带语法高亮。

继承：`FluCodeBox` → `QTextEdit`。

## 用法

```cpp
#include "controls/FluCodeBox.h"

auto* w = new FluCodeBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCodeBox(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void sizeChanged()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setCodeText(QString code)` |
| `ignore()` |

## 样式

`FluCodeBox` 在构造与主题切换时自动加载 `FluCodeBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluCodeBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
