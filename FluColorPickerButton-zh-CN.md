# FluColorPickerButton

> **语言：** [English](FluColorPickerButton) | 简体中文

*分类：媒体与图形 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

展示所选色块的取色入口按钮，与 `FluColorView` 搭配使用。

继承：`FluColorPickerButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluColorPickerButton.h"

auto* w = new FluColorPickerButton(this);
```

## API
### 信号
| 信号 |
|---|
| `void colorChanged(QColor color)` |

### 公有槽
| 槽 |
|---|
| `setColor(m_color)` |

### 公有方法
| 方法 |
|---|
| `setFixedSize(30, 30)` |
| `onThemeChanged()` |
| `showColorFlyout()` |

## 样式

`FluColorPickerButton` 在构造与主题切换时自动加载 `FluColorPickerButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluColorPickerButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluImageBox](FluImageBox-zh-CN)
- [FluGifBox](FluGifBox-zh-CN)
- [FluScintilla](FluScintilla-zh-CN)
- [FluTerminalWidget](FluTerminalWidget-zh-CN)
- [FluStar](FluStar-zh-CN)
