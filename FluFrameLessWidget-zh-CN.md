# FluFrameLessWidget

> **语言：** [English](FluFrameLessWidget) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 framelesshelper（静态链接）的无边框窗口基类：自定义标题栏、拖拽/缩放、窗口阴影与贴边，外观随主题变化。

继承：`FluFrameLessWidget` → `framelesshelper::FramelessWidget`。

## 用法

```cpp
#include "controls/FluFrameLessWidget.h"

auto* w = new FluFrameLessWidget(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluFrameLessWidget(QWidget *parent = nullptr)` | 构造函数。 |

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

`FluFrameLessWidget` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)
- [FluMSWindow](FluMSWindow-zh-CN)
- [FluWindowKitWidget](FluWindowKitWidget-zh-CN)
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN)
- [FluWindowKitTitleBar](FluWindowKitTitleBar-zh-CN)
