# FluRepeatButton（重复按钮）

> **语言：** [English](FluRepeatButton) | 简体中文

## 概述

`FluRepeatButton` 是 Fluent Design 风格的重复按钮，继承自 `QPushButton`。与标准按钮类似，当用户持续按住按钮时 `clicked` 事件会连续触发，适用于增量控制场景（如音量加减、滚动、数值步进等）。

主要特点：

- 内置点击计数器：通过内部 `m_clickedCount` 跟踪总点击次数。
- `clickedCountChanged(int)` 信号仅在通过 `setClickCount()` 显式设置计数时发射。
- 自动加载主题感知 QSS。

默认固定尺寸 **200 × 30 px**。

## 用法

### 基本重复按钮

```cpp
#include "controls/FluRepeatButton.h"

auto repeatBtn = new FluRepeatButton(this);
repeatBtn->setFixedSize(120, 30);
repeatBtn->setText("按住点击");
```

### 跟踪总点击次数

```cpp
auto repeatBtn = new FluRepeatButton(this);
repeatBtn->setText("+1");

// 内部 clickedCount 在每次 clicked 信号时递增
// 使用 getClickCount() 读取当前计数
connect(repeatBtn, &QPushButton::clicked, this, [=]() {
    qDebug() << "总点击数：" << repeatBtn->getClickCount();
});
```

### 编程方式设置点击计数

```cpp
repeatBtn->setClickCount(0);  // 重置计数器
// 将发射 clickedCountChanged 信号
```

### 响应计数变化

```cpp
auto repeatBtn = new FluRepeatButton(this);
repeatBtn->setText("递增");

auto* label = new QLabel("计数：0", this);
connect(repeatBtn, &FluRepeatButton::clickedCountChanged, this, [=](int count) {
    label->setText(QString("计数：%1").arg(count));
});
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluRepeatButton(QWidget *parent = nullptr)` | 创建点击计数初始化为 0 的重复按钮（200 × 30 px）。 |

### 方法

| 方法 | 说明 |
|---|---|
| `void setClickCount(int count)` | 设置点击计数并发射 `clickedCountChanged(int)`。 |
| `int getClickCount()` | 返回当前累计点击计数。 |

### 信号

| 信号 | 说明 |
|---|---|
| `void clickedCountChanged(int clickCount)` | 调用 `setClickCount()` 时发射。 |
| `void clicked(bool checked = false)` | 继承自 `QPushButton`，每次点击发射（按住时连续发射）。 |

### 公有槽

| 槽 | 说明 |
|---|---|
| `void onThemeChanged()` | 主题切换时重新加载 QSS。 |

### 内部行为

构造函数中连接了内部 lambda，在每次 `clicked` 信号时递增计数器：

```cpp
connect(this, &FluRepeatButton::clicked, [=](bool) { m_clickedCount++; });
```

该计数器为内部使用，**不会自动发射** `clickedCountChanged`。只有显式调用 `setClickCount()` 才会发射该信号。

## 样式 / QSS

`FluRepeatButton` 在构造时及主题切换时自动加载 `FluRepeatButton.qss`。QSS 文件位于 `stylesheet/{light,dark,atomOneDark}/FluRepeatButton.qss`。

QSS 遵循与 `FluPushButton` 相同的模式，包含标准状态：

| 状态 | 选择器 |
|---|---|
| 默认 | `FluRepeatButton { ... }` |
| 悬停 | `FluRepeatButton:hover { ... }` |
| 按下 | `FluRepeatButton:pressed { ... }` |
| 禁用 | `FluRepeatButton:disabled { ... }` |

## 注意事项

- `FluRepeatButton` 继承自 `QPushButton`。"重复"行为（按住时连续触发点击）依赖 QPushButton 的 `autoRepeat` 属性。Qt 默认 `autoRepeat` 为 `false`——如需真正的重复行为，需调用 `repeatBtn->setAutoRepeat(true)`，并可通过 `setAutoRepeatInterval()` 和 `setAutoRepeatDelay()` 控制时序。
- `m_clickedCount` 在每次点击时静默递增，不会自动发射 `clickedCountChanged`；需调用 `setClickCount()` 才能触发信号。
- `getClickCount()` 返回普通 `int`（非 const）。可通过 `setClickCount(0)` 重置计数器。
- 默认构造尺寸为 200 × 30 px，可调用 `setFixedSize()` 覆盖。
- 控件名"RepeatButton"与 WinUI 3 / UWP 中的同名控件对齐。若要实现真正 WinUI 兼容的重复行为，请确保开启 `autoRepeat`。
