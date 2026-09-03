# FluHyperLinkButton

> **语言：** [English](FluHyperLinkButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

超链接样式按钮，以强调色下划线文本呈现，用于跳转或打开链接。继承 `QPushButton`，保留标准点击语义。

继承：`FluHyperLinkButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluHyperLinkButton.h"

auto* w = new FluHyperLinkButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluHyperLinkButton(const QString& linkUrl, QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `const QString& linkUrl() const` |
| `void setLinkUrl(const QString& linkUrl)` |

## 样式

`FluHyperLinkButton` 在构造与主题切换时自动加载 `FluHyperLinkButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluHyperLinkButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
- [FluDropDownButton](FluDropDownButton-zh-CN)
