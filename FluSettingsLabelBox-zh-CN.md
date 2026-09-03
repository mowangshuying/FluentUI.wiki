# FluSettingsLabelBox

> **语言：** [English](FluSettingsLabelBox) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

设置行容器（图标 + 标题 + 描述 + 右侧控件），用于构建设置页面。

继承：`FluSettingsLabelBox` → `FluWidget`。

## 用法

```cpp
#include "controls/FluSettingsLabelBox.h"

auto* w = new FluSettingsLabelBox(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSettingsLabelBox(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setIcon(QIcon icon)` |
| `void setTitleInfo(QString title, QString info)` |
| `void setVersion(QString version)` |

## 样式

`FluSettingsLabelBox` 在构造与主题切换时自动加载 `FluSettingsLabelBox.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSettingsLabelBox.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
