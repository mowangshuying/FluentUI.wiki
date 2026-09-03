# FluAppBarButton

> **语言：** [English](FluAppBarButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

由 `FluAwesomeType` 图标与文本标签组成的应用栏项，面向 `FluCommandBar` 风格工具栏，支持常规/悬停/按下/禁用视觉状态。

继承：`FluAppBarButton` → `FluWidget`。

## 用法

```cpp
#include "controls/FluAppBarButton.h"

auto* w = new FluAppBarButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluAppBarButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setAwesomeType(FluAwesomeType awesomeType)` |
| `FluAwesomeType getAwesomeType()` |
| `void setText(QString text)` |
| `QString getText()` |
| `void setShortCut(QKeySequence keySequence)` |
| `void setEnabled(bool enabled)` |

## 样式

`FluAppBarButton` 在构造与主题切换时自动加载 `FluAppBarButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluAppBarButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
