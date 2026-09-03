# FluTabBarItem

> **语言：** [English](FluTabBarItem) | 简体中文

*分类：数据与集合 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

单个页签头项，含标题、关闭按钮与 `tabWidth`/`pressed` 属性，选中态由父级 `FluTabBar` 动画驱动。

继承：`FluTabBarItem` → `FluWidget`。

## 用法

```cpp
#include "controls/FluTabBarItem.h"

auto* w = new FluTabBarItem(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluTabBarItem(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `tabWidth` | `int` | `tabWidth` | `setTabWidth` | `` |
| `pressed` | `bool` | `getPressed` | `setPressed` | `` |

### 信号
| 信号 |
|---|
| `void clicked()` |
| `void sizeChanged()` |
| `void clickedCloseButton(FluTabBarItem* item)` |
| `void visualStateChanged()` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void setSelected(bool isSel)` |
| `bool getSelected()` |
| `void setText(QString text)` |
| `QString getText()` |
| `int getWidgetWidth()` |
| `void adjustWidgetSize()` |
| `bool getPressed() const` |
| `void setPressed(bool p)` |
| `int tabWidth()` |
| `void setTabWidth(int w)` |

## 样式

`FluTabBarItem` 在构造与主题切换时自动加载 `FluTabBarItem.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluTabBarItem.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluListView](FluListView-zh-CN)
- [FluListViewItem](FluListViewItem-zh-CN)
- [FluListViewItemDelegate](FluListViewItemDelegate-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTableItemDelegate](FluTableItemDelegate-zh-CN)
