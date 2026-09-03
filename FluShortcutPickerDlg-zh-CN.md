# FluShortcutPickerDlg

> **语言：** [English](FluShortcutPickerDlg) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluShortcutPicker` 的对话框外壳，用于录入新快捷键并提示冲突。

继承：`FluShortcutPickerDlg` → `FluMessageBox`。

## 用法

```cpp
#include "controls/FluShortcutPickerDlg.h"

auto* w = new FluShortcutPickerDlg(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluShortcutPickerDlg(QWidget* parent = nullptr)` | 构造函数。 |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `std::vector<QString> getKeyTexts()` |
| `void setKeyTexts(std::vector<QString> keyTexts)` |
| `void updateKeys()` |
| `void clearLabels()` |
| `QString keyToString(int key, bool isShift = false)` |

## 样式

`FluShortcutPickerDlg` 在构造与主题切换时自动加载 `FluShortcutPickerDlg.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluShortcutPickerDlg.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
