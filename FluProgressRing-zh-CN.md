# FluProgressRing（环形进度条）

> **语言：** [English](FluProgressRing) | 简体中文

## 概述

`FluProgressRing` 是一个环形（圆形）进度指示器，同时支持**确定模式**和**不确定模式**。它通过自定义 `paintEvent` 绘制圆弧，支持中心百分比文本显示和透明/不透明轨道背景切换。

**基类：** `FluWidget`
**头文件：** `#include "controls/FluProgressRing.h"`

主要特性：
- 默认尺寸：**60 x 60 px**（构造函数中通过 `setFixedSize` 设置）。
- **自适应笔宽：** 线宽根据环形尺寸缩放，通过 `qBound(3.0, minWH * 0.1, 6.0)` 计算，使小环（25px/30px）保持协调、大环不太细。
- **确定模式：** 根据 `curValue` 在 `[minValue, maxValue]` 范围内绘制对应比例的圆弧。更新通过 `QPropertyAnimation` 平滑过渡（**200 ms，OutCubic**），不再瞬间跳变。
- **不确定模式：**（`setWorking(true)`）绘制单个约 90°（25%）的弧段，通过无限循环的 `QPropertyAnimation`（**1200 ms，Linear**，0→360 取模回绕）**顺时针**连续旋转——无跳变、无手动定时器。
- 可选的中心百分比文本（`setShowText(true)`）。
- 轨道可见性切换：透明（默认）或可见灰色圆环（`setTransparentTrack`）。
- 主题感知颜色：通过 QSS 注入。已为 Light / Dark / AtomOneDark 三主题提供 `FluProgressRing.qss`，通过 `qproperty-progressColor` / `qproperty-trackColor` / `qproperty-textColor` 注入颜色。

## 用法

### 不确定环形进度条（旋转）

```cpp
#include "controls/FluProgressRing.h"

auto progressRing = new FluProgressRing(parentWidget);
progressRing->move(50, 50);
progressRing->setWorking(true);
```

### 确定环形进度条（带百分比文本）

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->move(50, 50);
progressRing->setShowText(true);

// 通过定时器或信号驱动进度；数值平滑过渡
QTimer* timer = new QTimer(parentWidget);
timer->setInterval(100);
timer->start();

int times = 0;
QObject::connect(timer, &QTimer::timeout, [&]() {
    times = (times + 1) % 100;
    progressRing->setCurValue(times);
});
```

### 小尺寸确定环形

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setFixedSize(30, 30);
progressRing->setShowText(true);
progressRing->setCurValue(85);
```

### 切换轨道背景可见性

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setWorking(true);

// 显示可见灰色轨道环
progressRing->setTransparentTrack(false);

// 隐藏轨道（默认行为）
progressRing->setTransparentTrack(true);
```

### 自定义值范围

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setMinMaxValue(0, 200);
progressRing->setCurValue(150);  // 75% 进度
```

### 在代码中覆盖颜色

```cpp
auto progressRing = new FluProgressRing(parentWidget);
progressRing->setWorking(true);

// 以编程方式覆盖主题提供的颜色
progressRing->setProgressColor(QColor(255, 0, 0));
progressRing->setTrackColor(QColor(200, 200, 200));
progressRing->setTextColor(QColor(0, 0, 0));
```

## API

### 公开方法

| 方法 | 说明 |
|---|---|
| `void setMinMaxValue(int minValue, int maxValue)` | 设置值范围，默认 `0..100`。 |
| `void setCurValue(int curValue)` | 设置当前进度值，平滑动画到新值（200 ms OutCubic）。 |
| `int getCurValue()` | 获取当前进度值。 |
| `void setWorking(bool isWorking)` | `true` = 不确定旋转模式；`false` = 确定模式。 |
| `bool getWorking()` | 是否处于不确定旋转模式。 |
| `void setShowText(bool isShowText)` | `true` = 在中心显示百分比文本；`false` = 无文本。 |
| `bool getShowText()` | 是否显示百分比文本。 |
| `void setTransparentTrack(bool isTransparentTrack)` | `true` = 轨道不可见（默认）；`false` = 轨道为可见灰色圆环。 |
| `bool getTransparentTrack()` | 轨道是否透明。 |
| `QColor getProgressColor() const` | 获取进度（圆弧）颜色。 |
| `void setProgressColor(const QColor& color)` | 设置进度（圆弧）颜色，覆盖主题提供的值。 |
| `QColor getTrackColor() const` | 获取轨道圆环颜色。 |
| `void setTrackColor(const QColor& color)` | 设置轨道圆环颜色。 |
| `QColor getTextColor() const` | 获取百分比文本颜色。 |
| `void setTextColor(const QColor& color)` | 设置百分比文本颜色。 |

三组颜色访问器（`getProgressColor`/`setProgressColor`、`getTrackColor`/`setTrackColor`、`getTextColor`/`setTextColor`）以内部 `Q_PROPERTY` 暴露（`progressColor`、`trackColor`、`textColor`），因此既可通过 QSS 的 `qproperty-*` 设置，也可在代码中设置。

### 继承自 `FluWidget`

所有标准 `FluWidget` / `QWidget` 方法均可使用：
- `setFixedSize(int w, int h)` -- 默认 60x60，可改为任意正方形尺寸。
- `resize()`、`move()` 等。

## 样式 / QSS

`FluProgressRing` 使用自定义 `paintEvent` 渲染，但颜色不再硬编码。控件在构造时加载主题对应的 **`FluProgressRing.qss`**，并在主题切换时通过 `onThemeChanged()` 重新加载。QSS 通过 Qt `qproperty-*` 选择器注入颜色，由 `paintEvent` 读取：

```css
/* stylesheet/light/FluProgressRing.qss */
FluProgressRing {
    qproperty-progressColor: rgb(0, 90, 158);
    qproperty-trackColor: rgb(229, 229, 229);
    qproperty-textColor: rgb(26, 26, 26);
}
```

**主题颜色（通过 QSS 注入）：**

| 主题 | progressColor | trackColor | textColor |
|---|---|---|---|
| 浅色 | `rgb(0, 90, 158)` | `rgb(229, 229, 229)` | `rgb(26, 26, 26)` |
| 暗色 | `rgb(118, 185, 237)` | `rgb(60, 60, 60)` | `rgb(255, 255, 255)` |
| AtomOneDark | `rgb(82, 139, 255)` | `rgb(60, 60, 60)` | `rgb(255, 255, 255)` |

自定义颜色的方式：
- 覆盖 QSS 文件（或调用 `FluStyleSheetUtils::setQssByFileName()` 传入自定义路径），或
- 在代码中调用 `setProgressColor()` / `setTrackColor()` / `setTextColor()` —— 这些方法会覆盖 QSS 注入的值。

## 注意事项

1. **尺寸灵活性** -- 默认尺寸 60x60 px，但可通过 `setFixedSize()` 设置为任意大小。环形根据 `min(width, height)` 自动缩放。
2. **不确定模式动画** -- 调用 `setWorking(true)` 后，单个约 90° 的弧段持续绕圆周旋转。旋转由无限循环的 `QPropertyAnimation`（**1200 ms，Linear**）驱动。角度范围为 `0..360`，360 回绕到 0（视觉上为同一角度），因此**无跳变、无手动定时器**——原先基于 3 ms `QTimer` 的实现已移除。弧段**顺时针**旋转。
3. **确定模式过渡** -- `setCurValue()` 会以 **200 ms**、`OutCubic` 缓动从当前值动画到目标值，进度条平滑滑动而非跳变。当 `setWorking(true)` 处于激活状态时，`setCurValue()` 不进行动画。
4. **自适应笔宽** -- 线宽为 `qBound(3.0, minWH * 0.1, 6.0)`。小环（如 25px/30px）会获得更细、更协调的笔宽，而非固定的 6 px。
5. **百分比文本** -- 仅在确定模式（`getWorking() == false`）且 `getShowText() == true` 时显示。文本格式为 `"{value}%"`，计算方式为 `curValue * 100 / (maxValue - minValue)`。
6. **相关控件** -- Gallery 还演示了 `FluBusyProgressRing`，这是一个独立的多点旋转忙碌指示器控件（参见 `ProgressRingPageCode3.md`）。
7. **无信号** -- `FluProgressRing` 不发射进度相关信号。请使用轮询（`getCurValue()`）或通过自己的定时器/信号驱动更新。