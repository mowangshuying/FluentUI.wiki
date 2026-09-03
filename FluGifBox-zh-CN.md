# FluGifBox

> **语言：** [English](FluGifBox) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QLabel` 包装，通过 `QMovie` 播放 GIF 动画，按主题切换分别配置亮/暗色 GIF 路径。

继承：`FluGifBox` → `QLabel`。

## 用法

```cpp
#include "controls/FluGifBox.h"

auto* w = new FluGifBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluGifBox(QString lightGifPath, QString darkGifPath, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setFixedSize(int h, int w)` |

## 样式

`FluGifBox` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
- [FluTriangle](FluTriangle-zh-CN)
