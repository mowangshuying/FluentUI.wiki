# FluRotationButton

> **语言：** [English](FluRotationButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

图标通过 `QPropertyAnimation` 持续（或定角度）旋转的按钮，常用于刷新/加载类操作。

继承：`FluRotationButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluRotationButton.h"

auto* w = new FluRotationButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluRotationButton(QWidget* parent = nullptr)` | 构造函数。 |
| `FluRotationButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onTimeOut()` |
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setAwesomeType(FluAwesomeType awesomeType)` |
| `void setRotation(bool b)` |
| `void setReserveAngle(int reserveAngle)` |

## 样式

`FluRotationButton` 在构造与主题切换时自动加载 `FluRotationButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluRotationButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
