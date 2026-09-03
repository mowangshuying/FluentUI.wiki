# FluValueObject

> **语言：** [English](FluValueObject) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

持有可动画 float `value` 属性的极简 `QObject`，用作动画代理。

继承：`FluValueObject` → `QObject`。

## 用法

```cpp
#include "controls/FluValueObject.h"

auto* w = new FluValueObject(this);
```

## API
### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `value` | `float` | `getValue` | `setValue` | `` |

## 样式

`FluValueObject` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
