# FluSlider（滑块）

> **语言：** [English](FluSlider) | 简体中文

## 概述

`FluSlider` 继承自 `QSlider`，是 Fluent Design 风格的滑块控件，在标准 `QSlider` 基础上新增：

- **WinUI 3 风格手柄**：通过 `paintEvent` 程序化绘制（外圈边框 + 内圈强调色填充 + 阴影），悬停/按下时带缩放动画。
- **悬浮数值提示框**：拖动或键盘调节时跟随手柄显示当前值。
- **刻度标签**（可选）：标尺风格，水平模式在下方、垂直模式在右侧显示数值刻度。
- **点击跳值动画**：纯点击（无拖动）时手柄数值平滑过渡到目标位置。
- **只读模式**：阻止一切用户输入，但仍可通过 `setValue()` 程序化设置。
- **完整 QSS 定制**：滑轨（groove）、已填充段（sub-page）、未填充段（add-page）均可 QSS 定制，手柄由程序绘制以匹配 WinUI 3 外观。

## 用法

### 基本水平滑块

```cpp
#include "controls/FluSlider.h"

auto hSlider = new FluSlider(this);
hSlider->setOrientation(Qt::Horizontal);
hSlider->setMinimum(0);
hSlider->setMaximum(100);
hSlider->setSingleStep(10);

connect(hSlider, &QSlider::valueChanged, [](int v) { qDebug() << v; });
```

### 垂直滑块

```cpp
auto vSlider = new FluSlider(this);
vSlider->setOrientation(Qt::Vertical);
vSlider->setMinimum(0);
vSlider->setMaximum(100);
vSlider->setSingleStep(5);
vSlider->setFixedSize(24, 200);
```

### 带刻度标签

```cpp
auto tickSlider = new FluSlider(this);
tickSlider->setOrientation(Qt::Horizontal);
tickSlider->setMinimum(0);
tickSlider->setMaximum(100);
tickSlider->setSingleStep(10);
tickSlider->setTickMarkEnabled(true);
tickSlider->setTickMarkInterval(10);   // 每 10 个单位一个标签
tickSlider->setFixedWidth(300);
```

### 关闭提示框

```cpp
slider->setTooltipEnabled(false);
```

### 只读显示

```cpp
auto display = new FluSlider(this);
display->setReadOnly(true);
display->setMinimum(0);
display->setMaximum(100);
display->setValue(42);   // 正常工作——仅阻止用户输入
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluSlider(QWidget* parent = nullptr)` | 构造水平滑块。 |
| `FluSlider(Qt::Orientation orientation, QWidget* parent = nullptr)` | 构造指定方向的滑块。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `setTooltipEnabled(bool)` / `isTooltipEnabled()` | 显示或隐藏拖动/键盘操作时的悬浮数值提示框。默认 `true`。 |
| `setTickMarkEnabled(bool)` / `isTickMarkEnabled()` | 启用标尺风格的刻度及数值标签。水平模式下最小高度增至约 64px。默认 `false`。 |
| `setTickMarkInterval(int)` / `getTickMarkInterval()` | 刻度标签的数值间隔。端点始终绘制。默认 10。 |
| `setReadOnly(bool)` / `isReadOnly()` | 阻止鼠标/键盘输入，同时保留 `setValue()` 功能。默认 `false`。 |
| `setHandleScale(qreal)` / `handleScale()` | 手柄缩放因子（悬停/按下时内部动画驱动）。默认 1.0。 |

### Q_PROPERTY

| 属性 | 类型 | 说明 |
|------|------|------|
| `handleScale` | `qreal` | 动画化的手柄缩放，由 `QPropertyAnimation` 在 mouseEnter/Leave/Press/Release 时驱动。 |
| `animValue` | `int` | 点击跳值的动画过渡值；内部调用 `QSlider::setValue`。 |

### 继承自 QSlider

所有标准 `QSlider` 方法均可使用：`setMinimum`/`setMaximum`、`setSingleStep`、`setOrientation`、`setValue`、`value()`、`valueChanged(int)` 等。

## 样式 / QSS

`FluSlider.qss` 定义**滑轨（groove）**、**已填充段（sub-page）**和**未填充段（add-page）**的样式。**手柄不通过 QSS 样式化**——在 `paintEvent` 中以主题感知颜色程序化绘制：

| 元素 | Light | Dark | AtomOneDark |
|------|-------|------|-------------|
| 滑轨 | `rgb(134,134,134)` | `rgb(154,154,154)` | 同 Dark |
| 已填充段 | `rgb(0,90,158)` | `rgb(118,185,237)` | 强调色 |
| 手柄内圈填充 | `rgb(0,90,158)` | `rgb(118,185,237)` | `rgb(82,139,255)` |
| 手柄外圈边框 | `rgb(255,255,255)` | `rgb(69,69,69)` | `rgb(44,48,54)` |

最小尺寸（QSS）：水平 150×20px，垂直 20×150px。

禁用状态：滑轨淡化为深灰，手柄填充/边框均变暗。

## 注意事项

- 手柄在悬停时缩放至约 1.2×，按下时约 0.9×，释放后平滑回到 1.0×（150ms `OutCubic`）。
- 纯点击（鼠标移动 < 4px）触发 200ms 动画跳值；拖动则直接 `setValue` 以获得最大响应性。
- 提示框是 `Qt::Tool | Qt::FramelessWindowHint | Qt::WindowStaysOnTopHint` 的无边框 `QLabel`，其样式表随主题由 `updateTooltipStyle()` 更新。
- 自动隐藏：键盘调节后若未在拖动，提示框 1 秒后自动隐藏。
- `readOnly` 为 `true` 时，所有鼠标/键盘事件被 `event->ignore()` 忽略，但代码中的 `setValue()` 仍有效。
