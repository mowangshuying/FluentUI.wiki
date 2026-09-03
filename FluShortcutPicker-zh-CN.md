# FluShortcutPicker

> **语言：** [English](FluShortcutPicker) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

键盘快捷键采集控件，捕获组合键（如 Ctrl+Shift+F）并以 Fluent 样式展示，配合 `FluShortcutPickerDlg` 使用。

继承：`FluShortcutPicker` → `FluWidget`。

## 用法

```cpp
#include "controls/FluShortcutPicker.h"

auto* w = new FluShortcutPicker(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluShortcutPicker(QWidget* parent = nullptr)` | 构造函数。 |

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
| `void updateKeys()` |
| `void clearLabels()` |

## 样式

`FluShortcutPicker` 在构造与主题切换时自动加载 `FluShortcutPicker.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluShortcutPicker.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
