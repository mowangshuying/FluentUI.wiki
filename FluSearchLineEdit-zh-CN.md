# FluSearchLineEdit

> **语言：** [English](FluSearchLineEdit) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

由 `FluLineEdit` 与搜索图标、内嵌清除按钮组合的搜索框，回车时发出搜索请求。

继承：`FluSearchLineEdit` → `FluWidget`。

## 用法

```cpp
#include "controls/FluSearchLineEdit.h"

auto* w = new FluSearchLineEdit(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluSearchLineEdit(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void onSearchButtonClicked()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QString getText()` |
| `void setText(QString text)` |
| `void setPlaceholderText(QString text)` |
| `QString getPlaceholderText()` |
| `void setEnabled(bool enabled)` |

## 样式

`FluSearchLineEdit` 在构造与主题切换时自动加载 `FluSearchLineEdit.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluSearchLineEdit.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
- [FluAutoSuggestBox](FluAutoSuggestBox-zh-CN)
