# FluRatingControl（星级评分控件）

> **语言：** [English](FluRatingControl) | 简体中文

## 概述

`FluRatingControl` 是继承自 `FluWidget` 的 5 星评分控件，完全使用 `QPainter` 绘制（无子控件），对标 WinUI 3 `RatingControl`，支持**半星精度（0.5 步进）**、点击选中、悬停预览、程序化设置值以及 `valueChanged` 信号。

控件固定大小为 170×45px。

## 用法

### 基本用法

```cpp
#include "controls/FluRatingControl.h"

auto rating = new FluRatingControl(this);
```

### 设置 / 读取评分值

```cpp
rating->setValue(3.5);         // 支持半星（0.0、0.5、1.0、…、5.0）
double v = rating->getValue(); // 0.0 .. 5.0
```

### 响应评分变化

```cpp
connect(rating, &FluRatingControl::valueChanged, this, [](double v) {
    qDebug() << "评分变为" << v;
});
```

### 只读展示（如平均分）

```cpp
rating->setReadOnly(true);   // 禁用悬停预览与点击编辑
rating->setValue(4.5);
```

### 点击清空

默认情况下，点击当前已选中的值会把评分清零（WinUI `IsClearEnabled` 语义）：

```cpp
rating->setClearEnabled(true);   // 默认开启；点击当前值即可清空
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluRatingControl(QWidget* parent = nullptr)` | 构造评分控件（170×45、5 颗星、已启用鼠标跟踪）。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `double getValue() const` | 返回当前评分（0.0–5.0，按 0.5 步进对齐）。 |
| `void setValue(double value)` | 设置评分。限制在 `[0, MaxRating]` 内并按 0.5 对齐；变化时发射 `valueChanged`。 |
| `bool isReadOnly() const` | 返回是否禁用悬停/点击编辑。 |
| `void setReadOnly(bool readOnly)` | 启用/禁用编辑。 |
| `bool isClearEnabled() const` | 返回点击当前值是否清空。 |
| `void setClearEnabled(bool clearEnabled)` | 启用/禁用点击清空。 |

### Qt 属性

| 属性 | 类型 | 访问 | 通知 |
|------|------|------|------|
| `value` | `double` | `getValue()` / `setValue(double)` | `valueChanged(double)` |

### 信号

| 信号 | 说明 |
|------|------|
| `valueChanged(double value)` | 评分变化时发射（包括清零为 `0`）。 |

### 重写的保护方法

| 方法 | 说明 |
|------|------|
| `paintEvent(QPaintEvent*)` | 用 `QPainter` 绘制 5 颗星，通过裁剪实现半星填充。 |
| `mousePressEvent(QMouseEvent*)` | 根据指针位置设置评分（或根据设置清空）。 |
| `mouseMoveEvent(QMouseEvent*)` | 更新悬停预览。 |
| `leaveEvent(QEvent*)` | 清除悬停预览。 |

## 样式 / QSS

`FluRatingControl` 使用 `FluRatingControl.qss` 控制背景与禁用透明度，星的绘制由控件自身按主题取色完成：

| 角色 | AtomOneDark | Dark | Light |
|------|-------------|------|-------|
| 强调色（已选星） | rgb(82,139,255) | rgb(118,185,237) | rgb(0,90,158) |
| 空星描边 | rgb(120,124,130) | rgb(150,150,154) | rgb(169,169,174) |

## 注意事项

- **半星** 既支持程序化赋值，也支持悬停/点击输入（指针落在星的左半或右半）。
- 当 `IsClearEnabled` 开启（默认）时，**点击当前已选中的值**会将评分清零为 `0`。
- 星形为标准五角星 `QPainterPath`；对小数部分使用裁剪绘制实心区域。
- 控件固定 170×45。如需其他布局，可调整 `m_maxRating`、`starValueAt()`/`paintEvent()` 中的星大小与间距。