# FluFrameLessTitleBar

> **语言：** [English](FluFrameLessTitleBar) | 简体中文

*分类：无边框窗口 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

framelesshelper 窗口的标题栏：暴露 `titleLabelAlignment`、最小化/最大化/关闭按钮与 `extended`/`hideWhenClose` 属性。

继承：`FluFrameLessTitleBar` → `QWidget`。

## 用法

```cpp
#include "controls/FluFrameLessTitleBar.h"

auto* w = new FluFrameLessTitleBar(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluFrameLessTitleBar(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `titleLabelAlignment` | `Qt::Alignment` | `titleLabelAlignment` | `setTitleLabelAlignment` | `titleLabelAlignmentChanged` |
| `minimizeButton` | `QPushButton*` | `minimizeButton` | `` | `` |
| `maximizeButton` | `QPushButton*` | `maximizeButton` | `` | `` |
| `closeButton` | `QPushButton*` | `closeButton` | `` | `` |
| `extended` | `bool` | `isExtended` | `setExtended` | `extendedChanged` |
| `hideWhenClose` | `bool` | `isHideWhenClose` | `setHideWhenClose` | `hideWhenCloseChanged` |
| `titleLabelVisible` | `bool` | `titleLabelVisible` | `setTitleLabelVisible` | `titleLabelVisibleChanged` |
| `windowIconSize` | `QSize` | `windowIconSize` | `setWindowIconSize` | `windowIconSizeChanged` |
| `windowIconVisible` | `bool` | `windowIconVisible` | `setWindowIconVisible` | `windowIconVisibleChanged` |
| `titleFont` | `QFont` | `titleFont` | `setTitleFont` | `titleFontChanged` |

### 信号
| 信号 |
|---|
| `void extendedChanged()` |
| `void titleLabelAlignmentChanged()` |
| `void hideWhenCloseChanged()` |
| `void titleLabelVisibleChanged()` |
| `void windowIconSizeChanged()` |
| `void windowIconVisibleChanged()` |
| `void titleFontChanged()` |

### 公有方法
| 方法 |
|---|
| `Q_NODISCARD QRect windowIconRect() const` |
| `Q_NODISCARD bool windowIconVisible_real() const` |
| `Q_NODISCARD bool isInTitleBarIconArea(const QPoint& pos) const` |
| `Q_NODISCARD QFont defaultFont() const` |
| `Q_NODISCARD FontMetrics titleLabelSize() const` |
| `Q_NODISCARD int titleLabelMaxWidth() const` |
| `Q_SLOT void updateMaximizeButton()` |
| `Q_SLOT void updateTitleBarColor()` |
| `Q_SLOT void updateChromeButtonColor()` |
| `Q_SLOT void retranslateUi()` |
| `Q_NODISCARD bool mouseEventHandler(QMouseEvent* event)` |
| `Q_NODISCARD Qt::Alignment titleLabelAlignment() const` |
| `void setTitleLabelAlignment(const Qt::Alignment value)` |
| `ifndef Q_OS_MACOS Q_NODISCARD QPushButton* minimizeButton() const` |
| `Q_NODISCARD QPushButton* maximizeButton() const` |
| `Q_NODISCARD QPushButton* closeButton() const` |
| `endif Q_NODISCARD bool isExtended() const` |
| `void setExtended(const bool value)` |
| `Q_NODISCARD bool isHideWhenClose() const` |
| `void setHideWhenClose(const bool value)` |
| `Q_NODISCARD bool titleLabelVisible() const` |
| `void setTitleLabelVisible(const bool value)` |
| `Q_NODISCARD QSize windowIconSize() const` |
| `void setWindowIconSize(const QSize& value)` |
| `Q_NODISCARD bool windowIconVisible() const` |
| `void setWindowIconVisible(const bool value)` |
| `Q_NODISCARD QFont titleFont() const` |
| `void setTitleFont(const QFont& value)` |

## 样式

`FluFrameLessTitleBar` 在构造与主题切换时自动加载 `FluFrameLessTitleBar.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluFrameLessTitleBar.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluFrameLessWidget](FluFrameLessWidget-zh-CN)
- [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)
- [FluMSWindow](FluMSWindow-zh-CN)
- [FluWindowKitWidget](FluWindowKitWidget-zh-CN)
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN)
