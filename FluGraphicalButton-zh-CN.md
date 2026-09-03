# FluGraphicalButton

> **语言：** [English](FluGraphicalButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

以图片/像素图作为视觉主体的按钮，适用于图形化图标按钮。悬停/按下反馈通过透明度与缩放变化实现。

继承：`FluGraphicalButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluGraphicalButton.h"

auto* w = new FluGraphicalButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluGraphicalButton(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluGraphicalButton` 在构造与主题切换时自动加载 `FluGraphicalButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluGraphicalButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
