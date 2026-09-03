# FluExpander

> **语言：** [English](FluExpander) | 简体中文

*分类：布局与容器 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

可折叠容器：标题行切换内容区的展开/收起动画，`contentHeight` 属性驱动动画并发出 `contentHeightChanged` 信号。

继承：`FluExpander` → `FluWidget`。

## 用法

```cpp
#include "controls/FluExpander.h"

auto* w = new FluExpander(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluExpander(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `contentHeight` | `int` | `getContentHeight` | `setContentHeight` | `contentHeightChanged` |

### 信号
| 信号 |
|---|
| `void contentHeightChanged()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |
| `virtual void onClicked()` |

### 公有方法
| 方法 |
|---|
| `bool getDown()` |
| `void setDown(bool isDown)` |
| `void setTopRadius0(bool isTopRadius0)` |
| `QHBoxLayout* getWrap1Layout()` |
| `QVBoxLayout* getWrap2Layout()` |
| `QSize sizeHint() const` |
| `int getContentHeight() const` |
| `void setContentHeight(int newContentHeight)` |

## 样式

`FluExpander` 在构造与主题切换时自动加载 `FluExpander.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluExpander.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFlowLayout](FluFlowLayout-zh-CN)
- [FluDockManager](FluDockManager-zh-CN)
- [FluHScrollView](FluHScrollView-zh-CN)
- [FluVScrollView](FluVScrollView-zh-CN)
- [FluFWScrollView](FluFWScrollView-zh-CN)
