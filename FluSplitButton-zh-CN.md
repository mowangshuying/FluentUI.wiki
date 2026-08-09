# FluSplitButton（分割按钮）

> **语言：** [English](FluSplitButton) | 简体中文

## 概述

`FluSplitButton` 是 Fluent Design 风格的分割按钮——由两部分组成的按钮，左侧为主操作区域，右侧为带向下箭头图标的下拉触发器。它继承自 `FluWidget`（而非 `QPushButton`）。

该控件被设计为**可组合的基础构件**：无论点击哪个区域都会发射 `clicked()` 信号，开发者需自行提供下拉内容（如 `FluColorFlyout`、`QMenu` 或任何自定义弹出控件）。

主要特点：

- 双区域布局：文字按钮 + 下拉箭头按钮。
- `setText()` 设置主区域标签。
- `setEnabled()` 同步传播到两个内部按钮。
- 自动加载主题感知 QSS 和箭头图标刷新。

默认固定高度 **30 px**。

## 用法

### 带颜色选择器弹出框的基本分割按钮

```cpp
#include "controls/FluSplitButton.h"
#include "controls/FluColorFlyout.h"
#include "controls/FluColorButton.h"

auto splitBtn = new FluSplitButton(this);
splitBtn->setText("选择颜色");
splitBtn->setFixedSize(130, 30);

connect(splitBtn, &FluSplitButton::clicked, this, [=]() {
    auto* flyout = new FluColorFlyout(splitBtn);
    flyout->setAttribute(Qt::WA_DeleteOnClose);

    flyout->addColorButton(new FluColorButton(QColor(255, 0, 0)), 0, 0);
    flyout->addColorButton(new FluColorButton(QColor(0, 128, 0)), 0, 1);
    flyout->addColorButton(new FluColorButton(QColor(0, 0, 255)), 0, 2);

    connect(flyout, &FluColorFlyout::colorChanged, this, [](QColor color) {
        qDebug() << "选中颜色：" << color.name();
    });

    flyout->show();
});
```

### 简单纯文字分割按钮

```cpp
auto splitBtn = new FluSplitButton(this);
splitBtn->setText("字体选项");
splitBtn->setFixedSize(130, 30);

connect(splitBtn, &FluSplitButton::clicked, this, []() {
    qDebug() << "分割按钮被点击 — 在此显示弹出框。";
});
```

### 禁用分割按钮

```cpp
splitBtn->setEnabled(false);
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluSplitButton(QWidget *parent = nullptr)` | 创建空文字区域 + 向下箭头图标按钮的分割按钮。 |

### 方法

| 方法 | 说明 |
|---|---|
| `void setText(QString text)` | 设置主（左侧）按钮区域的文字。 |
| `void setEnabled(bool enabled)` | 启用/禁用控件及两个内部按钮。 |

### 信号

| 信号 | 说明 |
|---|---|
| `void clicked()` | 文字按钮或下拉按钮被点击时发射。 |

### 公有槽

| 槽 | 说明 |
|---|---|
| `void onThemeChanged()` | 为当前主题更新箭头图标并重新加载 QSS。 |

### 保护成员

| 成员 | 类型 | 说明 |
|---|---|---|
| `m_mainLayout` | `QHBoxLayout*` | 持有两个按钮的内部布局。 |
| `m_dropDownButton` | `QPushButton*` | 右侧向下箭头按钮。 |
| `m_textButton` | `QPushButton*` | 左侧文字按钮。 |

## 样式 / QSS

`FluSplitButton` 在构造时及主题切换时通过 `FluStyleSheetUtils::setQssByFileName()` 加载 `FluSplitButton.qss`。QSS 文件位于 `stylesheet/{light,dark,atomOneDark}/FluSplitButton.qss`。

内部按钮使用 `objectName` 进行 QSS 定向：

| 控件 | objectName | 作用 |
|---|---|---|
| 文字按钮 | `"textBtn"` | 主操作区域 |
| 下拉按钮 | `"dropDownBtn"` | 箭头触发器 |

主题变化时，`onThemeChanged()` 使用 `FluIconUtils::getFluentIcon(FluAwesomeType::ChevronDown, theme)` 刷新向下箭头图标。

## 注意事项

- `FluSplitButton` 继承自 `FluWidget`（即 `QWidget`），**不是** `QPushButton`。
- 分割按钮**不包含**内置菜单或弹出框。开发者需在 `clicked()` 信号响应中自行实现下拉行为。
- 文字按钮和下拉按钮都发射同一个 `clicked()` 信号——没有"下拉点击"与"文字点击"的区分。如需区分，请自行访问内部控件。
- 与 `FluDropDownButton`（内置 `FluMenu`）不同，`FluSplitButton` 是更灵活的原始构件。
- 使用 `setFixedSize()` 设置宽度和高度；控件无默认宽度。
- Gallery 中的 `FluColorFlyout` 示例是该控件的经典用法模式。
