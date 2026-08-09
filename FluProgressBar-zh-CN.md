# FluProgressBar（进度条）

> **语言：** [English](FluProgressBar) | 简体中文

## 概述

`FluProgressBar` 是一个水平进度指示器，同时支持**确定模式**（已知进度）和**不确定模式**（耗时未知）。它遵循 WinUI 3 进度条设计规范，使用自定义绘制 -- 3 像素高、1 像素居中轨道、不确定模式下的双滑块交错动画，以及确定模式下的平滑过渡效果。

**基类：** `QProgressBar`
**头文件：** `#include "controls/FluProgressBar.h"`

主要特性：
- 固定高度：**3 px**（在构造函数中设置）。
- **确定模式：** 平滑动画填充（`setValue` 时 167 ms OutCubic 过渡）。
- **不确定模式：** 两个交错滑动的色块，2.0 秒循环周期，使用 WinUI 3 样条曲线近似。
- **状态颜色：** Normal（主题强调色）、Paused（黄色 `#FCE100`）、Error（红色）。
- 在确定与不确定模式切换时有 167 ms 的交叉淡入淡出过渡。
- 主题切换时自动更新颜色。

## 用法

### 确定进度条

```cpp
#include "controls/FluProgressBar.h"

auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);
progressBar->setValue(75);  // 平滑动画填充至 75%
```

### 不确定进度条

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);
progressBar->setWorking(true);  // 启动双滑块滑动动画
```

### 模式切换

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);

// 先以不确定模式启动
progressBar->setWorking(true);

// 当进度已知时切换到确定模式：
progressBar->setWorking(false);
progressBar->setValue(60);  // 平滑动画到 60%
```

### 状态指示（Normal / Paused / Error）

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setFixedWidth(300);
progressBar->setValue(45);

// 标记为暂停（黄色）
progressBar->setState(FluProgressBar::State::Paused);

// 标记为错误（红色）
progressBar->setState(FluProgressBar::State::Error);

// 恢复正常（主题强调色）
progressBar->setState(FluProgressBar::State::Normal);
```

### 使用标准 QProgressBar 范围

```cpp
auto progressBar = new FluProgressBar(parentWidget);
progressBar->setRange(0, 200);  // 继承自 QProgressBar
progressBar->setValue(100);     // 50% 进度
```

## API

### 枚举 -- `FluProgressBar::State`

| 值 | 说明 | 视觉效果 |
|---|---|---|
| `Normal` | 默认运行状态 | 主题强调色填充 |
| `Paused` | 用户暂停操作 | 黄色（`#FCE100`）填充 |
| `Error` | 操作遇到错误 | 红色填充（随主题变化） |

### 公开方法

| 方法 | 说明 |
|---|---|
| `void setValue(int value)` | 设置进度值。从当前位置平滑动画过渡（167 ms）。重写 `QProgressBar::setValue` 以驱动内部动画。 |
| `void setWorking(bool working)` | `true` = 不确定模式（双滑块动画）；`false` = 确定模式。模式切换时有 167 ms 交叉淡入淡出。 |
| `bool isWorking() const` | 是否处于不确定模式。 |
| `void setState(State state)` | 设置视觉状态（Normal / Paused / Error）。 |
| `State getState() const` | 获取当前状态。 |

### 继承自 `QProgressBar`

所有标准 `QProgressBar` 方法均可使用：
- `setRange(int minimum, int maximum)` -- 默认 `0..100`。
- `setMinimum(int)` / `setMaximum(int)`
- `value()` -- 当前值。
- `setTextVisible(bool)` -- 默认已禁用文本显示。

### Qt 属性

| 属性 | 类型 | 访问 | 说明 |
|---|---|---|---|
| `animProgress` | `double` | 读写（内部） | 归一化 [0, 1] 的动画进度值，驱动绘制。 |
| `determinateOpacity` | `double` | 读写（内部） | 模式切换时确定填充的不透明度。 |

## 样式 / QSS

`FluProgressBar` 使用自定义 `paintEvent` 渲染，大部分视觉属性由代码控制而非 QSS。QSS 文件（`FluProgressBar.qss`）提供基础样式，但大部分会被自定义绘制覆盖。

**主题颜色（直接绘制）：**

| 主题 | 轨道 | 填充（Normal） | 填充（Paused） | 填充（Error） |
|---|---|---|---|---|
| 浅色 | `rgba(0,0,0,114)` | `rgb(0,90,158)` | `#FCE100` | `rgb(121,35,39)` |
| 暗色 | `rgba(255,255,255,139)` | `rgb(118,185,237)` | `#FCE100` | `rgb(255,153,164)` |
| AtomOneDark | `rgba(255,255,255,139)` | `rgb(82,139,255)` | `#FCE100` | `rgb(255,153,164)` |

**几何规格（WinUI 3 规范）：**
- 进度条高度：3 px（整个控件高度）
- 轨道：1 px 居中线条，圆角半径 0.5
- 填充 / 色块：完整 3 px 高度，圆角半径 1.5
- 不确定模式色块宽度：进度条宽度的 40%

## 注意事项

1. **高度固定** -- 构造函数调用了 `setFixedHeight(3)`。不要垂直调整大小，自定义绘制器假设高度为 3 px。
2. **文本已隐藏** -- 构造函数中调用了 `setTextVisible(false)`，自定义绘制器不渲染文本标签。
3. **不确定模式动画由 QTimer 驱动**，间隔 16 ms（约 60 fps）。调用 `setWorking(true)` 时启动，`setWorking(false)` 时停止。
4. **不确定模式下 `setValue` 无效** -- 在 `isWorking() == true` 时调用 `setValue` 只更新底层 `QProgressBar` 的值，但不影响视觉显示，直到 `setWorking(false)` 被调用。
5. **交叉淡入淡出** -- 在确定与不确定模式之间切换时，两种表示方式同时绘制，互补的不透明度在 167 ms 内过渡。
6. **线程安全** -- 和所有 QWidget 子类一样，`FluProgressBar` 只能在 GUI 线程中访问。
