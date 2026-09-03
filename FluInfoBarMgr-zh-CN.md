# FluInfoBarMgr

> **语言：** [English](FluInfoBarMgr) | 简体中文

*分类：覆盖与反馈 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

为宿主控件排队并布局多个 `FluInfoBar` 的管理器（堆叠、自动关闭计时）。

继承：`FluInfoBarMgr` → `QObject`。

## 用法

```cpp
#include "controls/FluInfoBarMgr.h"

auto* w = new FluInfoBarMgr(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluInfoBarMgr(QObject* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `static void showInfoBar(QWidget* parentWidget, FluInfoBarSeverity severity, QString text, bool isCloseable = true, FluInfoBarPosition position = FluInfoBarPosition::TopCenter)` |
| `void addInfoBar(QWidget* parentWidget, FluInfoBar* infoBar, int disappearDuration = 800, FluInfoBarPosition position = FluInfoBarPosition::TopCenter)` |
| `void removeInfoBar(FluInfoBar* infoBar)` |

## 样式

`FluInfoBarMgr` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluDialog](FluDialog-zh-CN)
- [FluMessageBox](FluMessageBox-zh-CN)
- [FluInfoBar](FluInfoBar-zh-CN)
- [FluTeachingTip](FluTeachingTip-zh-CN)
- [FluTeachingTipContent](FluTeachingTipContent-zh-CN)
