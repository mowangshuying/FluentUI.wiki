# FluTimePickerAPView

> **语言：** [English](FluTimePickerAPView) | 简体中文

*分类：输入控件 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

`FluTimePickerAP` 的弹出面板，含 时/分/上下午 循环列。

继承：`FluTimePickerAPView` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTimePickerAPView.h"

auto* w = new FluTimePickerAPView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTimePickerAPView(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `maskBackgroundColorEx` | `QColor` | `getMaskBackgroundColorEx` | `setMaskBackgroundColorEx` | `` |
| `maskTextColorEx` | `QColor` | `getMaskTextColorEx` | `setMaskTextColorEx` | `` |

### 信号
| 信号 |
|---|
| `void clickedOk()` |
| `void clickedCancel()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `setBackgroundColorEx(color)` |
| `getBackgroundColorEx()` |
| `setTextColorEx(color)` |
| `getTextColorEx()` |
| `int getHour()` |
| `int getMinute()` |
| `void setHour(int hour)` |
| `void setMinute(int minute)` |
| `bool isAm()` |
| `void setAm(bool isAm)` |
| `void updateTime()` |
| `void setShadowEffect()` |

## 样式

`FluTimePickerAPView` 在构造与主题切换时自动加载 `FluTimePickerAPView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTimePickerAPView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluSearchLineEdit](FluSearchLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluTextEdit](FluTextEdit-zh-CN)
- [FluTextEditWrap](FluTextEditWrap-zh-CN)
