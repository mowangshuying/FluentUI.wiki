# FluCodeExpander

> **语言：** [English](FluCodeExpander) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluExpander` 子类，折叠/展开 `FluCodeBox` 示例代码块，供 Gallery 展示框使用（`setCodeByPath`）。

继承：`FluCodeExpander` → `FluExpander`。

## 用法

```cpp
#include "controls/FluCodeExpander.h"

auto* w = new FluCodeExpander(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluCodeExpander(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void setCodeText(QString code)` |
| `void setCodeByPath(QString fileName)` |

## 样式

`FluCodeExpander` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
