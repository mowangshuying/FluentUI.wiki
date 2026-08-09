# FluInfoBadge（信息徽章）

> **语言：** [English](FluInfoBadge) | 简体中文

## 概述

`FluInfoBadge` 是一个小型通知徽章，附加在目标控件上，通常定位在目标右上角。它显示一个数值（超过 99 显示 "99+"），支持颜色编码的严重程度级别，并在值变化时播放弹出动画。

**基类：** `QLabel`
**头文件：** `#include "controls/FluInfoBadge.h"`

主要特性：
- 定位在目标控件的**右上角**（徽章中心对齐角落）。
- 超过 99 的值显示为 **"99+"**。
- 值为 **0 或以下**时自动**隐藏**徽章。
- 四种严重程度级别：`Info`、`Suc`、`Warn`、`Error` -- 每种各有 QSS 驱动的颜色。
- **弹出动画**（180 ms OutBack 缓动），每次调用 `setValue()` 时触发。
- 通过**事件过滤器**跟随目标控件 -- 移动/调整大小时重定位，目标隐藏时隐藏。
- 透明、不可交互的叠加层（`WA_TranslucentBackground` + `WA_TransparentForMouseEvents`）。

## 用法

### 基本静态值徽章

```cpp
#include "controls/FluInfoBadge.h"

auto targetWidget = new QWidget(parentWidget);
targetWidget->setFixedSize(40, 40);
targetWidget->setStyleSheet("background-color:gray;border-radius:4px;");
targetWidget->move(50, 30);

// 静态工厂方法：parent、target、级别、值
FluInfoBadge::setInfoBadge(parentWidget, targetWidget, FluInfoBadgeLevel::Info, 1);
```

### 不同级别和数值

```cpp
auto w1 = new QWidget(parent); w1->setFixedSize(40, 40); w1->move(50, 30);
auto w2 = new QWidget(parent); w2->setFixedSize(40, 40); w2->move(150, 30);
auto w3 = new QWidget(parent); w3->setFixedSize(40, 40); w3->move(250, 30);

FluInfoBadge::setInfoBadge(parent, w1, FluInfoBadgeLevel::Info,  1);
FluInfoBadge::setInfoBadge(parent, w2, FluInfoBadgeLevel::Warn,  22);
FluInfoBadge::setInfoBadge(parent, w3, FluInfoBadgeLevel::Error, 333);  // 显示 "99+"
```

### 交互式数值更新

```cpp
auto targetBtn = new FluPushButton(tr("点击递增"), parentWidget);
targetBtn->move(50, 30);

auto badge = FluInfoBadge::setInfoBadge(parentWidget, targetBtn, FluInfoBadgeLevel::Suc, 1);

QObject::connect(targetBtn, &FluPushButton::clicked, [=]() {
    badge->setValue(badge->getValue() + 1);  // 每次点击触发弹出动画
});
```

### 运行时更改级别

```cpp
FluInfoBadge* badge = FluInfoBadge::setInfoBadge(parent, target, FluInfoBadgeLevel::Info, 5);

// 稍后，升级为错误级别
badge->setLevel(FluInfoBadgeLevel::Error);
```

### 程序化隐藏徽章

```cpp
FluInfoBadge* badge = FluInfoBadge::setInfoBadge(parent, target, FluInfoBadgeLevel::Info, 5);

// 设值为 0 会自动隐藏徽章
badge->setValue(0);
```

## API

### 枚举 -- `FluInfoBadgeLevel`（全局，定义在 `FluInfoBadge.h` 中）

| 值 | QSS 属性字符串 | 典型用途 | 浅色主题颜色 | 暗色主题颜色 |
|---|---|---|---|---|
| `Info` | `"Info"` | 信息性 | `rgb(0,90,158)` | `rgb(118,185,237)` |
| `Suc` | `"Suc"` | 成功 | `rgb(15,123,15)` | `rgb(108,203,95)` |
| `Warn` | `"Warn"` | 警告 | `rgb(157,93,0)` | `rgb(252,225,0)` |
| `Error` | `"Error"` | 错误 / 告警 | `rgb(196,43,28)` | `rgb(255,153,164)` |

### 枚举 -- `FluInfoBadge::AnimState`

| 值 | 说明 |
|---|---|
| `Idle` | 无动画运行 |
| `Scaling` | 弹出缩放动画正在进行 |

### 静态方法

| 签名 | 说明 |
|---|---|
| `static FluInfoBadge* setInfoBadge(QWidget* parent, QWidget* target, FluInfoBadgeLevel level, int value = 0)` | 创建附加到 *target* 的徽章，返回实例指针（由 *parent* 管理）。若 *parent* 或 *target* 为 `nullptr` 则返回 `nullptr`。 |

### 公开方法

| 方法 | 说明 |
|---|---|
| `void setValue(int value)` | 设置徽章值，触发弹出动画。值 <= 0 隐藏徽章，值 > 99 显示为 "99+"。 |
| `int getValue() const` | 获取当前徽章值。 |
| `void setLevel(FluInfoBadgeLevel level)` | 设置严重程度级别，更新 QSS `level` 属性并重绘。 |
| `FluInfoBadgeLevel getLevel() const` | 获取当前严重程度级别。 |
| `void setTarget(QWidget* target)` | 将徽章附加到不同的目标控件，在新目标上安装事件过滤器。 |
| `QWidget* getTarget() const` | 获取当前目标控件。 |
| `void setBadgeColor(QColor color)` | 手动覆盖徽章填充颜色（绕过 QSS 级别颜色）。 |
| `QColor getBadgeColor() const` | 获取当前徽章填充颜色。 |
| `void setAnimScale(qreal scale)` | 设置动画缩放比例（由弹出动画内部驱动）。 |
| `qreal getAnimScale() const` | 获取当前动画缩放比例。 |

### 公开槽函数

| 槽函数 | 说明 |
|---|---|
| `void onThemeChanged()` | 重新加载当前主题的 QSS 文件，在构造函数中自动连接。 |

### Qt 属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `badgeColor` | `QColor` | 徽章背景填充颜色，通过 QSS `qproperty-badgeColor` 按级别设置。 |
| `animScale` | `qreal` | 弹出动画的缩放因子（1.0 = 正常大小）。 |

## 样式 / QSS

`FluInfoBadge` 在构造和每次主题切换时加载 `FluInfoBadge.qss`。QSS 使用 `level` 动态属性来应用每个级别的颜色。

**浅色主题：**
```css
FluInfoBadge {
    padding: 1px 3px 1px 3px;
    color: white;
}
FluInfoBadge[level="Info"]  { color: white; qproperty-badgeColor: rgb(0, 90, 158); }
FluInfoBadge[level="Suc"]   { color: white; qproperty-badgeColor: rgb(15, 123, 15); }
FluInfoBadge[level="Warn"]  { color: white; qproperty-badgeColor: rgb(157, 93, 0); }
FluInfoBadge[level="Error"] { color: white; qproperty-badgeColor: rgb(196, 43, 28); }
```

**暗色主题：**
```css
FluInfoBadge {
    padding: 1px 3px 1px 3px;
    color: black;
}
FluInfoBadge[level="Info"]  { color: black; qproperty-badgeColor: rgb(118, 185, 237); }
FluInfoBadge[level="Suc"]   { color: black; qproperty-badgeColor: rgb(108, 203, 95); }
FluInfoBadge[level="Warn"]  { color: black; qproperty-badgeColor: rgb(252, 225, 0); }
FluInfoBadge[level="Error"] { color: black; qproperty-badgeColor: rgb(255, 153, 164); }
```

**AtomOneDark 主题：**
```css
FluInfoBadge {
    padding: 1px 3px 1px 3px;
    color: black;
    border-radius: 8px;
    min-height: 14px;
    min-width: 14px;
}
FluInfoBadge[level="Info"]  { color: black; qproperty-badgeColor: rgb(82, 139, 255); }
FluInfoBadge[level="Suc"]   { color: black; qproperty-badgeColor: rgb(108, 203, 95); }
FluInfoBadge[level="Warn"]  { color: black; qproperty-badgeColor: rgb(252, 225, 0); }
FluInfoBadge[level="Error"] { color: black; qproperty-badgeColor: rgb(255, 153, 164); }
```

## 注意事项

1. **定位方式** -- 徽章定位在目标右上角：`x = target->x() + target->width() - badge->width() / 2`，`y = target->y() - badge->height() / 2`。位置被限制在父控件边界内。
2. **自动生命周期** -- 徽章在目标上安装事件过滤器。如果目标的 `ParentChange` 事件触发，徽章自动删除自身。如果目标被销毁，徽章也自动删除（连接到 `QObject::destroyed`）。
3. **可见性逻辑** -- 徽章在以下情况自动隐藏：
   - 值设为 0 或以下。
   - 目标控件被隐藏。
   当目标显示且值 > 0 时，徽章自动显示。
4. **弹出动画** -- 每次 `setValue()` 调用都触发一个从 0.6 到 1.0 的缩放动画，持续 180 ms，使用 OutBack 缓动曲线，产生弹性"弹出"效果。
5. **鼠标透明** -- 设置了 `WA_TransparentForMouseEvents`，徽章永不拦截鼠标事件，点击会穿透到下方的目标控件。
6. **文本渲染** -- 数值由自定义 `paintEvent` 绘制，而非 `QLabel` 的文本机制。`QLabel::text()` 持有字符串表示但绘制使用带有变换缩放的 `QPainter::drawText`。
