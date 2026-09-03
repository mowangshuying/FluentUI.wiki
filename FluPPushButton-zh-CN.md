# FluPPushButton

> **语言：** [English](FluPPushButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

属性化绘制的按钮：背景、边框、底边框与文本颜色均以 `QColor` Q_PROPERTY 暴露，可在不使用 QSS 的情况下逐实例定制配色。

继承：`FluPPushButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluPPushButton.h"

auto* w = new FluPPushButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluPPushButton(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `ppBackgroundColor` | `QColor` | `getBackgroundColor` | `setBackgroundColor` | `` |
| `ppBorderColor` | `QColor` | `getBorderColor` | `setBorderColor` | `` |
| `ppBottomBorderColor` | `QColor` | `getBottomBorderColor` | `setBottomBorderColor` | `` |
| `ppTextColor` | `QColor` | `getTextColor` | `setTextColor` | `` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QColor getBackgroundColor()` |
| `void setBackgroundColor(QColor color)` |
| `QColor getBorderColor()` |
| `void setBorderColor(QColor color)` |
| `QColor getBottomBorderColor()` |
| `void setBottomBorderColor(QColor color)` |
| `QColor getTextColor()` |
| `void setTextColor(QColor color)` |

## 样式

`FluPPushButton` 在构造与主题切换时自动加载 `FluPPushButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluPPushButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
