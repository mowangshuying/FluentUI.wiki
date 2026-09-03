# FluWindowkitButton

> **语言：** [English](FluWindowkitButton) | 简体中文

*分类：按钮与基础 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

标题栏窗口控制按钮（最小化/最大化/关闭），为常规/选中/禁用状态分别配置图标，供 `FluWindowKitTitleBar` 使用。

继承：`FluWindowkitButton` → `QPushButton`。

## 用法

```cpp
#include "controls/FluWindowkitButton.h"

auto* w = new FluWindowkitButton(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluWindowkitButton(QWidget *parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `iconNormal` | `QIcon` | `iconNormal` | `setIconNormal` | `` |
| `iconChecked` | `QIcon` | `iconChecked` | `setIconChecked` | `` |
| `iconDisabled` | `QIcon` | `iconDisabled` | `setIconDisabled` | `` |

### 信号
| 信号 |
|---|
| `void doubleClicked()` |

### 公有方法
| 方法 |
|---|
| `void init()` |
| `QIcon iconNormal() const` |
| `void setIconNormal(const QIcon &icon)` |
| `QIcon iconChecked() const` |
| `void setIconChecked(const QIcon &icon)` |
| `QIcon iconDisabled() const` |
| `void setIconDisabled(const QIcon &icon)` |
| `void reloadIcon()` |
| `void checkStateSet() override` |

## 样式

`FluWindowkitButton` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluHyperLinkButton](FluHyperLinkButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)
