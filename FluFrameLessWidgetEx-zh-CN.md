# FluFrameLessWidgetEx

> **语言：** [English](FluFrameLessWidgetEx) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

扩展无边框窗口变体，在 `FluFrameLessWidget` 之上提供更多外观/定制钩子。

继承：`FluFrameLessWidgetEx` → `framelesshelper::FramelessWidget`。

## 用法

```cpp
#include "controls/FluFrameLessWidgetEx.h"

auto* w = new FluFrameLessWidgetEx(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluFrameLessWidgetEx(QWidget *parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void updateStyleSheet()` |

### 公有方法
| 方法 |
|---|
| `virtual void waitReady()` |
| `virtual void initialize()` |

## 样式

`FluFrameLessWidgetEx` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
- [FluMSWindow](FluMSWindow-zh-CN)
- [FluWindowKitWidget](FluWindowKitWidget-zh-CN)
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN)
- [FluWindowKitTitleBar](FluWindowKitTitleBar-zh-CN)
