# FluRoundMenuView

> **语言：** [English](FluRoundMenuView) | 简体中文

*分类：弹出与菜单 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

圆角菜单内部使用的 `QListWidget` 列表，渲染可选行；`btSpacing` 控制条目间距。

继承：`FluRoundMenuView` → `QListWidget`。

## 用法

```cpp
#include "controls/FluRoundMenuView.h"

auto* w = new FluRoundMenuView(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluRoundMenuView(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `btSpacing` | `bool` | `getBTSpacing` | `setBTSpacing` | `` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void insertItem(int row, QListWidgetItem* item)` |
| `void addItem(QListWidgetItem* item)` |
| `QListWidgetItem* takeItem(int row)` |
| `void setItemHeight(int height)` |
| `void setMaxVisibleItems(int num)` |
| `int getMaxVisibleItems()` |
| `int heightForAnimation(QPoint pos, FluMenuAniType aniType)` |
| `int itemsHeight()` |
| `bool getBTSpacing()` |
| `void setBTSpacing(bool isBTSpacing)` |
| `void hockEvent(QEvent* event)` |

## 样式

`FluRoundMenuView` 在构造与主题切换时自动加载 `FluRoundMenuView.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluRoundMenuView.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluVFlyout](FluVFlyout-zh-CN)
- [FluMenu](FluMenu-zh-CN)
- [FluRoundMenu](FluRoundMenu-zh-CN)
- [FluPMenu](FluPMenu-zh-CN)
- [FluToolTip](FluToolTip-zh-CN)
