# FluDisplayBoxEx

> **语言：** [English](FluDisplayBoxEx) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

扩展展示框，在 `FluDisplayBox` 基础上增加附加内容区，用于复合示例。

继承：`FluDisplayBoxEx` → `FluWidget`。

## 用法

```cpp
#include "controls/FluDisplayBoxEx.h"

auto* w = new FluDisplayBoxEx(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluDisplayBoxEx(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setTitle(QString title)` |
| `QHBoxLayout* getBodyLayout()` |
| `QVBoxLayout* getBodyContentLayout()` |
| `QVBoxLayout* getBodyRightLayout()` |
| `FluCodeExpander* getCodeExpander()` |
| `void setCodeByPath(QString fileName)` |
| `void setBodyWidgetFixedHeight(int height)` |

## 样式

`FluDisplayBoxEx` 在构造与主题切换时自动加载 `FluDisplayBoxEx.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluDisplayBoxEx.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
