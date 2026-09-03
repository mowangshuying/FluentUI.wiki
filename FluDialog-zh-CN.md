# FluDialog

> **语言：** [English](FluDialog) | 简体中文

*分类：覆盖与反馈 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

应用 Fluent QSS 的 `QDialog`（圆角、主题化标题/内容/按钮区）。

继承：`FluDialog` → `QDialog`。

## 用法

```cpp
#include "controls/FluDialog.h"

auto* w = new FluDialog(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDialog(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `setFixedSize(width, height)` |

## 样式

`FluDialog` 在构造与主题切换时自动加载 `FluDialog.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDialog.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluMessageBox](FluMessageBox-zh-CN)
- [FluInfoBar](FluInfoBar-zh-CN)
- [FluInfoBarMgr](FluInfoBarMgr-zh-CN)
- [FluTeachingTip](FluTeachingTip-zh-CN)
- [FluTeachingTipContent](FluTeachingTipContent-zh-CN)
