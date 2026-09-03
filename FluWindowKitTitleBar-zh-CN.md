# FluWindowKitTitleBar

> **语言：** [English](FluWindowKitTitleBar) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

qwindowkit 窗口的标题栏：图标/标题区 + `FluWindowkitButton` 最小化/最大化/关闭按钮。

继承：`FluWindowKitTitleBar` → `QFrame`。

## 用法

```cpp
#include "controls/FluWindowKitTitleBar.h"

auto* w = new FluWindowKitTitleBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluWindowKitTitleBar(QWidget* parent = nullptr)` | 构造函数。 |

### 信号
| 信号 |
|---|
| `void minimizeRequested()` |
| `void maximizeRequested(bool max = false)` |
| `void closeRequested()` |
| `void pinRequested(bool pin = false)` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `void init()` |
| `void insertDefaultSpace(int index)` |
| `QWidget* widgetAt(int index) const` |
| `void setWidgetAt(int index, QWidget* widget)` |
| `QWidget* takeWidgetAt(int index)` |
| `QPushButton* iconButton() const` |
| `QMenuBar* menuBar()` |
| `QLabel* titleLabel() const` |
| `QPushButton* themeButton()` |
| `QPushButton* pinButton()` |
| `QPushButton* minButton() const` |
| `QPushButton* maxButton() const` |
| `QPushButton* closeButton() const` |
| `void setMenuBar(QMenuBar* menu)` |
| `void setTitleLabel(QLabel* label)` |
| `void setIconButton(QPushButton* btn)` |
| `void setThemeButton(QPushButton* bin)` |
| `void setPinButton(QPushButton* btn)` |
| `void setMinButton(QPushButton* btn)` |
| `void setMaxButton(QPushButton* btn)` |
| `void setCloseButton(QPushButton* btn)` |
| `QMenuBar* takeMenuBar()` |
| `QLabel* takeTitleLabel()` |
| `QPushButton* takeIconButton()` |
| `QPushButton* takeThemeButton()` |
| `QPushButton* takePinButton()` |
| `QPushButton* takeMinButton()` |
| `QPushButton* takeMaxButton()` |
| `QPushButton* takeCloseButton()` |
| `QWidget* hostWidget()` |
| `void setHostWidget(QWidget* w)` |
| `bool iconFollowWindow()` |
| `void setIconFollowWindow(bool value)` |
| `void titleChanged(const QString& text)` |
| `void iconChanged(const QIcon& icon)` |

## 样式

`FluWindowKitTitleBar` 在构造与主题切换时自动加载 `FluWindowKitTitleBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluWindowKitTitleBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)
- [FluMSWindow](FluMSWindow-zh-CN)
- [FluWindowKitWidget](FluWindowKitWidget-zh-CN)
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN)
