# FluAmPmView

> **语言：** [English](FluAmPmView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

展示 上午/下午 的垂直循环选择器，用于 `FluTimePickerAP` 内部。

继承：`FluAmPmView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluAmPmView.h"

auto* w = new FluAmPmView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluAmPmView(int fixedWidth = 80, QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void currentItemChanged()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QString getCurrentText()` |
| `void setAmPm(QString am, QString pm)` |
| `bool isAm()` |
| `void setAm(bool bAm)` |
| `void scrollUp()` |
| `void scrollDown()` |

## 样式

`FluAmPmView` 在构造与主题切换时自动加载 `FluAmPmView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluAmPmView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
