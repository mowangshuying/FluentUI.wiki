# FluRatingControl（星级评分控件）

> **语言：** [English](FluRatingControl) | 简体中文

## 概述

`FluRatingControl` 是继承自 `FluWidget` 的 5 星评分控件，内部水平排列 5 个 `FluStar` 标签。用户悬停在某颗星上时，其左侧（含自身）变为实心星、右侧变为空心星，从而实现评分选择。

构造函数中通过 `addStar()` 预创建 5 颗星，控件固定大小为 170×45px。

## 用法

### 基本用法

```cpp
#include "controls/FluRatingControl.h"

auto rating = new FluRatingControl(this);
// 默认：5 颗星，固定大小 170x45
```

### 读取当前评分

```cpp
int stars = rating->getNum();   // 0..4（最后悬停星的零基索引）
qDebug() << "评分:" << (stars + 1) << "/ 5";
```

> 注意：`getNum()` 返回的是零基索引（0–4）。显示给用户时需加 1。

### 监听悬停变化

```cpp
// 当前版本无专用信号；可通过 getNum() 轮询，或子类化并重写
// eventFilter 发射自定义信号。
```

### 追加星行（高级）

```cpp
// addStar() 会在布局中追加一行 5 颗星。
// 评分逻辑仍只处理第一行（前 5 颗）。
rating->addStar();
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluRatingControl(QWidget* parent = nullptr)` | 构造带 5 颗预创建星的评分控件，固定大小 170×45。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `addStar()` | 向内部布局追加一行 5 个 `FluStar` 实例。构造函数中自动调用一次。重复调用会新增行。 |
| `getNum()` | 返回最后悬停星的零基索引（0–4）。初始值为 0。 |
| `eventFilter(QObject*, QEvent*)` | 处理各星的 `HoverEnter` 事件，根据悬停位置填充/清空星。 |

### 公开槽

| 槽 | 说明 |
|---|------|
| `onThemeChanged()` | 按当前主题重新加载 `FluRatingControl.qss`。 |

### 内部状态

| 成员 | 类型 | 说明 |
|------|------|------|
| `m_num` | `int` | 零基评分索引，每次 `HoverEnter` 时更新。 |
| `m_stars` | `std::vector<FluStar*>` | 所有 `FluStar` 实例（每次 `addStar()` 调用添加 5 个）。 |

### 依赖

`FluStar` 是 `QLabel` 的子类，根据主题在空心星和实心星图标之间切换。它不设计为在 `FluRatingControl` 之外直接使用。

## 样式 / QSS

`FluRatingControl.qss` 非常精简——星的图标本身是由 `FluStar::onThemeChanged()` 渲染的主题色 Pixmap/Icon。

| 选择器 | 视觉效果 |
|--------|----------|
| `FluRatingControl` | `background-color: transparent; border: 1px solid transparent;` |
| `FluRatingControl:disabled` | `opacity: 0.4;` |

`FluStar` 通过内部的 `setEmptyStar()` / `setSolidStar()` 渲染空心或实心的主题色星形图标。

## 注意事项

- **仅悬停交互。** 当前实现仅在 `HoverEnter` 事件时更新 `m_num`，**不会发射信号**。不支持点击、键盘输入和持久选中。要构建生产级评分控件，需要子类化并添加 `valueChanged(int)` 信号及点击/键盘处理。
- `getNum()` 没有对应的 setter——无法通过程序预设评分。如需预设，子类化并添加 `setNum(int)` 方法，对各 `FluStar` 分别调用 `setSolidStar`/`setEmptyStar`。
- 控件固定 170×45 大小。如需更大变体，需增大 `FluStar` 图标尺寸并调整布局间距。
- 通过 `addStar()` 追加星行不会改变活动评分行；`eventFilter` 只处理前 5 颗星（索引 0–4）。
