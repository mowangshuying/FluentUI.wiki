# FluMessageBox

> **语言：** [English](FluMessageBox) | 简体中文

*分类：覆盖与反馈 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

基于 `QDialog` 的消息框（图标 + 标题 + 正文 + 按钮），应用 Fluent 样式。

继承：`FluMessageBox` → `QDialog`。

## 用法

```cpp
#include "controls/FluMessageBox.h"

auto* w = new FluMessageBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluMessageBox(QString title, QString info, QWidget* parent)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |
| `void onTitleChanged(QString title)` |
| `void onInfoChanged(QString info)` |

### 公有方法
| 方法 |
|---|
| `QString getTitle()` |
| `void setTitle(QString title)` |
| `QString getInfo()` |
| `void setInfo(QString info)` |

## 样式

`FluMessageBox` 在构造与主题切换时自动加载 `FluMessageBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluMessageBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluDialog](FluDialog-zh-CN)
- [FluInfoBar](FluInfoBar-zh-CN)
- [FluInfoBarMgr](FluInfoBarMgr-zh-CN)
- [FluTeachingTip](FluTeachingTip-zh-CN)
- [FluTeachingTipContent](FluTeachingTipContent-zh-CN)
