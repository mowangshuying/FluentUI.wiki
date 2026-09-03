# FluTeachingTip

> **语言：** [English](FluTeachingTip) | 简体中文

*分类：覆盖与反馈 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

指向目标控件的教学提示弹层，含标题/描述与可选操作按钮，到时自动消失。

继承：`FluTeachingTip` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTeachingTip.h"

auto* w = new FluTeachingTip(this);
```

## API
除基类外无新增成员。

## 样式

`FluTeachingTip` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluDialog](FluDialog-zh-CN)
- [FluMessageBox](FluMessageBox-zh-CN)
- [FluInfoBar](FluInfoBar-zh-CN)
- [FluInfoBarMgr](FluInfoBarMgr-zh-CN)
- [FluTeachingTipContent](FluTeachingTipContent-zh-CN)
