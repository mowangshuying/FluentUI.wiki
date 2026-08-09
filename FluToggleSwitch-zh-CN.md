# FluToggleSwitch（切换开关）

> **语言：** [English](FluToggleSwitch) | 简体中文

## 概述

`FluToggleSwitch` 是一个自定义绘制的 Fluent Design 切换开关控件。它向用户展示两个互斥选项（如开/关），选择后立即生效。该控件具有平滑的滑块动画、可配置的文本标签、多种尺寸变体和完整的主题支持。

**基类：** `FluWidget`

**头文件：** `#include "controls/FluToggleSwitch.h"`

## 用法

### 基本切换开关

```cpp
#include "controls/FluToggleSwitch.h"

// 使用默认设置创建切换开关
auto toggleSwitch = new FluToggleSwitch(this);
toggleSwitch->move(50, 50);

// 连接 checkedChanged 信号
connect(toggleSwitch, &FluToggleSwitch::checkedChanged, this, [](bool checked) {
    qDebug() << "开关状态:" << (checked ? "开" : "关");
});
```

### 带标签文本的切换开关

```cpp
auto sw = new FluToggleSwitch("Wi-Fi", this);
sw->move(50, 50);

// 随时可以更改显示文本
sw->setText("蓝牙");
```

### 开/关状态文本

```cpp
auto sw = new FluToggleSwitch(this);
sw->setOnOffText("开", "关");
sw->move(50, 50);

// 显示文本根据选中状态自动切换:
// 开启时显示"开"，关闭时显示"关"
```

### 不带文本的切换开关

```cpp
// 创建一个不带文本标签的开关（仅显示轨道和滑块）
auto sw = new FluToggleSwitch(this);
sw->setEmptyText(true);
sw->move(50, 50);
```

### 文本在左侧

```cpp
auto sw = new FluToggleSwitch("通知", this);
sw->setTextPosition(TextPosition::Left);
sw->move(50, 50);
```

### 尺寸变体

```cpp
// 正常尺寸（完整大小，缩放因子 1.0）
auto swNormal = new FluToggleSwitch("正常", this);
swNormal->setSize(SwitchSize::Normal);
swNormal->move(50, 50);

// 中等尺寸（0.8 倍缩放，默认）
auto swMedium = new FluToggleSwitch("中等", this);
swMedium->setSize(SwitchSize::Medium);
swMedium->move(50, 100);

// 小巧尺寸（0.6 倍缩放，文本为可读性考虑会被省略）
auto swSmall = new FluToggleSwitch;
swSmall->setSize(SwitchSize::Small);
swSmall->move(50, 150);
```

### 自定义颜色

```cpp
auto sw = new FluToggleSwitch("飞行模式", this);
sw->setFillColorOn(QColor(0, 120, 212));   // 开启时的轨道颜色
sw->setFillColor(QColor(237, 237, 237));    // 关闭时的轨道颜色
sw->setBorderColor(QColor(130, 130, 130));  // 关闭时的边框颜色
sw->setKnobColor(QColor(255, 255, 255));    // 滑块颜色
```

### 程序化控制

```cpp
auto sw = new FluToggleSwitch(this);

sw->setChecked(true);     // 开启
sw->setChecked(false);    // 关闭
sw->toggle();             // 切换当前状态

bool isOn = sw->isChecked();
```

## API

### 枚举类型

| 枚举 | 值 | 说明 |
|------|------|------|
| `TextPosition` | `Left`、`Right` | 文本标签相对于开关轨道的位置。默认：`Right`。 |
| `SwitchSize` | `Normal`、`Medium`、`Small` | 尺寸变体。Normal = 1.0 倍（44×22），Medium = 0.8 倍，Small = 0.6 倍。默认：`Medium`。 |

### Q_PROPERTY 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `checked` | `bool` | 开关是否处于开启状态。 |
| `text` | `QString` | 当前显示文本。 |
| `onText` | `QString` | 选中（开启）时显示的文本。 |
| `offText` | `QString` | 未选中（关闭）时显示的文本。 |
| `borderColor` | `QColor` | 轨道边框颜色（关闭状态）。 |
| `fillColor` | `QColor` | 轨道填充颜色（关闭状态）。 |
| `fillColorOn` | `QColor` | 轨道填充颜色（开启状态）。 |
| `knobColor` | `QColor` | 滑块（圆形）颜色。 |
| `textColor` | `QColor` | 标签文本颜色。 |

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluToggleSwitch(QWidget* parent = nullptr)` | 使用默认设置创建切换开关。 |
| `FluToggleSwitch(const QString& text, QWidget* parent = nullptr)` | 使用指定标签文本创建切换开关。 |

### 状态方法

| 方法 | 说明 |
|------|------|
| `bool isChecked() const` | 返回开关是否开启。 |
| `void setChecked(bool checked)` | 设置开关状态，并带动滑块动画。 |
| `void toggle()` | 切换当前状态。 |

### 文本方法

| 方法 | 说明 |
|------|------|
| `QString getText() const` | 返回当前显示文本。 |
| `void setText(const QString& text)` | 设置显示文本。 |
| `QString getOnText() const` | 返回开启状态文本。 |
| `void setOnText(const QString& text)` | 设置开启状态文本。 |
| `QString getOffText() const` | 返回关闭状态文本。 |
| `void setOffText(const QString& text)` | 设置关闭状态文本。 |
| `void setOnOffText(const QString& onText, const QString& offText)` | 同时设置开/关文本，并自动关闭 emptyText 模式。 |
| `bool isEmptyText() const` | 返回是否处于无文本显示模式。 |
| `void setEmptyText(bool empty)` | 为 true 时不显示任何文本。 |

### 布局方法

| 方法 | 说明 |
|------|------|
| `TextPosition getTextPosition() const` | 返回文本位置（Left 或 Right）。 |
| `void setTextPosition(TextPosition pos)` | 设置文本位置。 |

### 尺寸方法

| 方法 | 说明 |
|------|------|
| `SwitchSize getSize() const` | 返回当前尺寸变体。 |
| `void setSize(SwitchSize size)` | 设置尺寸变体，会重新计算所有度量值。 |

### 颜色方法

| 方法 | 说明 |
|------|------|
| `QColor getBorderColor() const` / `void setBorderColor(QColor)` | 轨道边框颜色（关闭时）。 |
| `QColor getFillColor() const` / `void setFillColor(QColor)` | 轨道填充颜色（关闭时）。 |
| `QColor getFillColorOn() const` / `void setFillColorOn(QColor)` | 轨道填充颜色（开启时）。 |
| `QColor getKnobColor() const` / `void setKnobColor(QColor)` | 滑块颜色。 |
| `QColor getTextColor() const` / `void setTextColor(QColor)` | 标签文本颜色。 |

### 动画属性

| 方法 | 说明 |
|------|------|
| `qreal getKnobX() const` / `void setKnobX(qreal x)` | 滑块水平位置（由 QPropertyAnimation 驱动）。 |

### 信号

| 信号 | 说明 |
|------|------|
| `void checkedChanged(bool checked)` | 选中状态变化时发射。 |
| `void toggled(bool checked)` | 开关切换时发射。 |

## 样式 / QSS

`FluToggleSwitch` 同时使用 QSS 和自定义绘制。QSS 文件 `FluToggleSwitch.qss` 通过 `qproperty-` 声明设置颜色属性：

```css
/* light 主题 */
FluToggleSwitch {
    qproperty-borderColor: rgb(130, 130, 130);
    qproperty-fillColor: rgb(237, 237, 237);
    qproperty-fillColorOn: rgb(0, 90, 158);
    qproperty-knobColor: rgb(255, 255, 255);
    qproperty-textColor: rgb(0, 0, 0);
}
```

轨道、滑块和阴影在 `paintEvent` 中通过 `QPainter` 渲染，使用上述颜色。主要视觉特性：

- **轨道：** 圆角矩形，填充颜色在关闭色和开启色之间平滑插值（随滑块动画过渡）。
- **滑块：** 抗锯齿圆形，带投影效果。鼠标悬停时半径增大 1px。
- **边框：** 细边框（Normal/Medium 为 0.7px，Small 为 0.5px）。
- **禁用状态：** 整体绘制使用 40% 不透明度。

## 注意事项

- `FluToggleSwitch` 使用自定义绘制（而非标准 Qt 控件的 QSS 样式），因此对视觉效果拥有完全控制。
- 滑块动画使用 `QPropertyAnimation`，持续 150ms，缓动曲线为 `OutCubic`。
- **尺寸行为：** 控件使用 `setFixedSize(sizeHint())`——更改文本、尺寸变体或文本位置会自动调整控件大小。
- **Small 尺寸文本：** 当 `SwitchSize::Small` 激活时，即使设置了文本也不会渲染，以保证可读性。
- **键盘支持：** 聚焦时按 Space、Return 和 Enter 键可切换开关状态。
- **`setOnOffText`** 会自动关闭 `emptyText` 模式。如需恢复无文本模式，请调用 `setEmptyText(true)`。
- 默认尺寸为 `SwitchSize::Medium`（0.8 倍缩放因子）。
- 向后兼容别名 `getChecked()` 等同于 `isChecked()`。
