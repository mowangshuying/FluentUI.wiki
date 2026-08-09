# FluProgressRing（环形进度条）

> **语言：** [English](FluProgressRing) | 简体中文

## 概述

`FluProgressRing` 是一个环形（圆形）进度指示器，同时支持**确定模式**和**不确定模式**。它通过自定义 `paintEvent` 绘制圆弧，支持中心百分比文本显示和透明/不透明轨道背景切换。

**基类：** `FluWidget`
**头文件：** `#include "controls/FluProgressRing.h"`

主要特性：
- 默认尺寸：**60 x 60 px**（构造函数中通过 `setFixedSize` 设置）。
- 轨道线宽：**6 px**，圆帽和圆形连接样式。
- **确定模式：** 根据 `curValue` 在 `[minValue, maxValue]` 范围内绘制对应比例的圆弧。
- **不确定模式：**（`setWorking(true)`）绘制一个 25% 圆周的弧，通过 3 ms 定时器持续旋转。
- 可选的中心百分比文本（`setShowText(true)`）。
- 轨道可见性切换：透明（默认）或可见灰色圆环。
- 主题感知颜色：随 Light / Dark / AtomOneDark 主题自动切换。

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

// 通过定时器或信号驱动进度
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

## API

### 公开方法

| 方法 | 说明 |
|---|---|
| `void setMinMaxValue(int minValue, int maxValue)` | 设置值范围，默认 `0..100`。 |
| `void setCurValue(int curValue)` | 设置当前进度值，触发重绘。 |
| `int getCurValue()` | 获取当前进度值。 |
| `void setWorking(bool isWorking)` | `true` = 不确定旋转模式；`false` = 确定模式。 |
| `bool getWorking()` | 是否处于不确定旋转模式。 |
| `void setShowText(bool isShowText)` | `true` = 在中心显示百分比文本；`false` = 无文本。 |
| `bool getShowText()` | 是否显示百分比文本。 |
| `void setTransparentTrack(bool isTransparentTrack)` | `true` = 轨道不可见（默认）；`false` = 轨道为可见灰色圆环。 |
| `bool getTransparentTrack()` | 轨道是否透明。 |

### 继承自 `FluWidget`

所有标准 `FluWidget` / `QWidget` 方法均可使用：
- `setFixedSize(int w, int h)` -- 默认 60x60，可改为任意正方形尺寸。
- `resize()`、`move()` 等。

## 样式 / QSS

`FluProgressRing` 完全使用自定义 `paintEvent` 渲染。没有独立的 `FluProgressRing.qss` 文件。所有颜色根据当前主题在代码中设置：

**主题颜色（直接绘制）：**

| 主题 | 轨道（非透明时） | 圆弧填充 | 文本颜色 |
|---|---|---|---|
| 浅色 | `rgb(211,211,211)` | `rgb(0,90,158)` | `black` |
| 暗色 | `rgb(154,154,154)` | `rgb(118,185,237)` | `white` |
| AtomOneDark | `rgb(154,154,154)` | `rgb(82,139,255)` | `white` |

如需自定义颜色或线宽，可继承 `FluProgressRing` 并重写 `paintEvent`。

## 注意事项

1. **尺寸灵活性** -- 默认尺寸 60x60 px，但可通过 `setFixedSize()` 设置为任意大小。环形根据 `min(width, height)` 自动缩放。
2. **不确定模式动画** -- 调用 `setWorking(true)` 后，一个 3 ms 间隔的 `QTimer` 持续旋转圆弧起始角度。圆弧覆盖 25% 的圆周。
3. **百分比文本** -- 仅在确定模式（`getWorking() == false`）且 `getShowText() == true` 时显示。文本格式为 `"{value}%"`，计算方式为 `curValue * 100 / (maxValue - minValue)`。
4. **定时器归属** -- 旋转动画定时器以 ring 的 *parent* 创建（而非 ring 本身）。请确保 parent 生命周期长于 ring，或在销毁前停止定时器。
5. **相关控件** -- Gallery 还演示了 `FluBusyProgressRing`，这是一个独立的多点旋转忙碌指示器控件（参见 `ProgressRingPageCode3.md`）。
6. **无信号** -- `FluProgressRing` 不发射进度相关信号。请使用轮询（`getCurValue()`）或通过自己的定时器/信号驱动更新。
