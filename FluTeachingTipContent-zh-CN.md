# FluTeachingTipContent

> **语言：** [English](FluTeachingTipContent) | 简体中文

*分类：覆盖与反馈 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluTeachingTip` 的内容面板，承载标题、描述、图片与按钮。

继承：`FluTeachingTipContent` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTeachingTipContent.h"

auto* w = new FluTeachingTipContent(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTeachingTipContent(QWidget* parent = nullptr)` | 构造函数。 |

## 样式

`FluTeachingTipContent` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluDialog](FluDialog-zh-CN)
- [FluMessageBox](FluMessageBox-zh-CN)
- [FluInfoBar](FluInfoBar-zh-CN)
- [FluInfoBarMgr](FluInfoBarMgr-zh-CN)
- [FluTeachingTip](FluTeachingTip-zh-CN)
