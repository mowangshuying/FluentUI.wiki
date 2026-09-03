# FluStyleButton

> **语言：** [English](FluStyleButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

强调色主按钮。支持 `pill` 布尔属性，通过 `[pill=true]` QSS 选择器在圆角矩形与全圆胶囊形状间切换。

继承：`FluStyleButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluStyleButton.h"

auto* w = new FluStyleButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluStyleButton(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `pill` | `bool` | `getPill` | `setPill` | `` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

## 样式

`FluStyleButton` 在构造与主题切换时自动加载 `FluStyleButton.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluStyleButton.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
