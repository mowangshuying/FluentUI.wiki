# FluAppBarToggleButton

> **语言：** [English](FluAppBarToggleButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

可勾选的应用栏项，图标 + 文本，选中时保持高亮，是 `FluAppBarButton` 的开关版本。

继承：`FluAppBarToggleButton` → `FluWidget`。

## 用法

```cpp
#include "controls/FluAppBarToggleButton.h"

auto* w = new FluAppBarToggleButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluAppBarToggleButton(FluAwesomeType awesomeType, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void clicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void updateIcon()` |
| `void setAwesomeType(FluAwesomeType awesomeType)` |
| `FluAwesomeType getAwesomeType()` |
| `void setText(QString text)` |
| `QString getText()` |
| `void setToggled(bool isToggled)` |
| `bool getToggled()` |
| `void setEnabled(bool enabled)` |

## 样式

`FluAppBarToggleButton` 在构造与主题切换时自动加载 `FluAppBarToggleButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluAppBarToggleButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
