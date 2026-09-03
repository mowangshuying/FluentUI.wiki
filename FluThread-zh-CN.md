# FluThread

> **语言：** [English](FluThread) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`QThread` 包装，接受 `std::function` 任务体（`FluThreadFunc`），简化临时工作线程。

继承：`FluThread` → `QThread`。

## 用法

```cpp
#include "controls/FluThread.h"

auto* w = new FluThread(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluThread(QObject* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void start(FluThreadFunc createFunc, FluThreadFunc runFunc, FluThreadFunc destoryFunc)` |
| `void run()` |

## 样式

`FluThread` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
