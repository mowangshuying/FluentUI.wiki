# FluComboBoxEx（增强下拉框）

> **语言：** [English](FluComboBoxEx) | 简体中文

## 概述

`FluComboBoxEx` 是一个自定义的 Fluent Design 下拉框（组合框）控件。它使用圆角指示菜单（`FluIndicatorRoundMenu`）作为下拉面板，支持动画箭头旋转、项目图标（包括 Fluent 图标）、占位符文本、键盘导航和完整的主题支持。

**基类：** `FluWidget`

**头文件：** `#include "controls/FluComboBoxEx.h"`

## 用法

### 基本下拉框

```cpp
#include "controls/FluComboBoxEx.h"

auto comboBox = new FluComboBoxEx(this);
comboBox->setFixedWidth(200);
comboBox->move(50, 50);
comboBox->addItem("蓝色");
comboBox->addItem("绿色");
comboBox->addItem("红色");
comboBox->addItem("黄色");

// 响应选择变化
connect(comboBox, &FluComboBoxEx::currentTextChanged, [](const QString& text) {
    qDebug() << "选中:" << text;
});
```

### 带占位符文本的下拉框

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->setFixedWidth(200);
comboBox->setPlaceholderText("请选择水果...");
comboBox->addItem("苹果");
comboBox->addItem("香蕉");
comboBox->addItem("樱桃");
```

### 带 Fluent 图标的下拉框

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->setFixedWidth(200);

// 添加带 Fluent 图标类型的项目
comboBox->addItem(FluAwesomeType::Settings, "设置");
comboBox->addItem(FluAwesomeType::Delete, "删除");
comboBox->addItem(FluAwesomeType::Share, "分享");

// 在下拉框本身设置前导图标
comboBox->setIcon(FluAwesomeType::Emoji2);
```

### 带 QIcon 项目的下拉框

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItem(QIcon(":/icons/star.png"), "收藏");
comboBox->addItem(QIcon(":/icons/bookmark.png"), "书签");
```

### 批量添加项目

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItems(QStringList {"选项 A", "选项 B", "选项 C"});
```

### 程序化控制

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItem("第一项");
comboBox->addItem("第二项");
comboBox->addItem("第三项");
comboBox->addItem("第四项");

// 按索引设置当前选项
comboBox->setCurrentIndex(2);  // 选中"第三项"

// 按文本查找项目
int idx = comboBox->findText("第四项");
if (idx >= 0)
    comboBox->setCurrentIndex(idx);

// 在指定位置插入项目
comboBox->insertItem(1, "插入项");

// 移除项目
comboBox->removeItem(0);

// 清空所有项目
comboBox->clear();
```

### 禁用特定项目

```cpp
auto comboBox = new FluComboBoxEx(this);
comboBox->addItem("选项 A");
comboBox->addItem("选项 B（禁用）");
comboBox->addItem("选项 C");

comboBox->setItemEnabled(1, false);  // 禁用第二项
```

## API

### Q_PROPERTY 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `currentIndex` | `int` | 当前选中项的索引。-1 表示无选择。 |
| `currentText` | `QString` | 当前选中项的文本。只读（通过 setCurrentIndex 间接设置）。 |
| `placeholderText` | `QString` | 无选中项时显示的占位符文本。 |
| `editable` | `bool` | 可编辑标志（已存储但内联编辑尚未实现）。 |
| `chevronRotation` | `qreal` | 箭头图标当前旋转角度（0–180°），由内部动画驱动。 |

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluComboBoxEx(QWidget* parent = nullptr)` | 创建一个空的下拉框。 |

### 项目管理

| 方法 | 说明 |
|------|------|
| `void addItem(QString text)` | 追加纯文本项目。 |
| `void addItem(FluAwesomeType type, QString text)` | 追加带 Fluent 图标的项目。 |
| `void addItem(QIcon icon, QString text)` | 追加带 QIcon 的项目。 |
| `void addItems(const QStringList& texts)` | 批量追加多个文本项目。 |
| `void addTextItem(QString text)` | 追加文本项目（同 `addItem(text)`）。 |
| `void addIconTextItem(FluAwesomeType type, QString text)` | 追加图标+文本项目（同 `addItem(type, text)`）。 |
| `void insertItem(int index, QString text)` | 在指定索引处插入文本项目。 |
| `void insertItem(int index, FluAwesomeType type, QString text)` | 在指定索引处插入图标+文本项目。 |
| `void removeItem(int index)` | 移除指定索引处的项目。 |
| `void clear()` | 移除所有项目。 |

### 项目访问

| 方法 | 说明 |
|------|------|
| `int count() const` | 返回项目总数。 |
| `int currentIndex() const` | 返回当前选中索引（无选择时为 -1）。 |
| `QString currentText() const` | 返回当前项的文本。 |
| `QString itemText(int index) const` | 返回指定索引项的文本。 |
| `QIcon itemIcon(int index) const` | 返回指定索引项的图标。 |
| `bool isItemEnabled(int index) const` | 返回指定项是否可用。 |
| `QString itemToolTip(int index) const` | 返回指定项的工具提示。 |

### 项目修改

| 方法 | 说明 |
|------|------|
| `void setItemText(int index, const QString& text)` | 设置指定索引项的文本。 |
| `void setItemIcon(int index, const QIcon& icon)` | 设置指定索引项的图标。 |
| `void setItemEnabled(int index, bool enabled)` | 启用/禁用指定索引项。 |
| `void setItemToolTip(int index, const QString& tooltip)` | 设置指定索引项的工具提示。 |

### 搜索

| 方法 | 说明 |
|------|------|
| `int findText(const QString& text) const` | 返回第一个匹配文本的索引，未找到返回 -1。 |

### 配置

| 方法 | 说明 |
|------|------|
| `void setCurrentIndex(int index)` | 设置当前选中索引。 |
| `void setMaxVisibleItems(int num)` | 设置下拉菜单中最多可见项目数。 |
| `void setPlaceholderText(const QString& text)` | 设置占位符文本。 |
| `void setEditable(bool editable)` | 设置可编辑标志（内联编辑尚未实现）。 |
| `void setEnabled(bool enabled)` | 启用/禁用下拉框。 |
| `void setIcon(FluAwesomeType type)` | 在文本按钮上设置前导 Fluent 图标。 |
| `void setText(QString text)` | 直接设置显示文本（绕过项目系统）。 |

### 子控件访问

| 方法 | 说明 |
|------|------|
| `QPushButton* getTextBtn()` | 返回内部文本显示按钮。 |
| `QPushButton* getIconBtn()` | 返回内部箭头图标按钮。 |

### 键盘导航

| 按键 | 行为 |
|------|------|
| 上箭头 | 选择前一项（循环到末尾）。 |
| 下箭头 | 选择下一项（循环到开头）。 |
| Enter / Return | 打开下拉菜单。 |
| Escape | 关闭下拉菜单。 |

### 信号

| 信号 | 说明 |
|------|------|
| `void clicked()` | 下拉框被点击时发射（打开下拉面板）。 |
| `void currentIndexChanged(int index)` | 当前索引变化时发射。 |
| `void currentTextChanged(const QString& text)` | 当前文本变化时发射。 |
| `void activated(int index)` | 项目被激活时发射。 |
| `void highlighted(int index)` | 项目被高亮时发射。 |
| `void chevronRotationChanged(qreal rotation)` | 箭头动画过程中发射。 |

## 样式 / QSS

`FluComboBoxEx` 的样式通过 `FluComboBoxEx.qss` 文件提供，共有三套主题。

关键 QSS 选择器和属性（light 主题）：

```css
/* 主容器 */
FluComboBoxEx {
    background-color: rgb(251, 251, 251);
    border: 1px solid rgb(229, 229, 229);
    border-radius: 4px;
}

FluComboBoxEx:hover {
    background-color: rgb(241, 241, 241);
    border: 1px solid rgb(220, 220, 220);
}

FluComboBoxEx:pressed {
    background-color: rgb(231, 231, 231);
    border: 1px solid rgb(210, 210, 210);
}

FluComboBoxEx:disabled {
    background-color: rgb(249, 249, 249);
    border: 1px solid rgb(238, 238, 238);
}

/* 文本按钮（内部） */
#textBtn {
    color: rgb(57, 57, 57);
    text-align: left;
    background-color: transparent;
    border: 1px solid transparent;
}

/* 占位符文本样式 */
#textBtn[isPlaceholder="true"] {
    color: rgb(117, 117, 117);
}

/* 图标/箭头按钮（内部） */
#iconBtn {
    background-color: transparent;
    border: 1px solid transparent;
}
```

下拉菜单由 `FluIndicatorRoundMenu` 实现，拥有独立的样式。菜单打开时箭头图标从 0° 旋转到 180°（关闭时旋转回来），动画持续 200ms，缓动曲线为 `OutQuad`。

占位符文本使用 QSS 属性选择器 `#textBtn[isPlaceholder="true"]` 配合 `style()->polish()` 在正常和弱化文本颜色之间切换。

## 注意事项

- `FluComboBoxEx` 是**自定义控件**——不继承自 `QComboBox`。下拉面板是 `FluIndicatorRoundMenu`（一个样式化的 `QMenu` 子类），而非标准组合框弹出窗口。
- **首项自动选中：** 当第一个项目被添加到空下拉框时，会自动选中（currentIndex 变为 0）。
- `setEditable(bool)` 方法会存储标志，但当前版本中内联文本编辑尚未实现。
- 箭头动画将 `ChevronDown` Fluent 图标从 0°（关闭）旋转到 180°（打开），提供视觉展开提示。
- 内部的 `m_textBtn` 和 `m_iconBtn` 是 `QPushButton` 实例，`objectName` 分别为 `"textBtn"` 和 `"iconBtn"`，用作 QSS 选择器。
- `findText()` 执行大小写敏感的精确字符串匹配。
- 插入或移除项目时会自动调整 `currentIndex`，尽可能保持逻辑选中位置不变。
- 下拉框默认高度为 30px。请使用 `setFixedWidth()` 设置所需宽度，因为控件没有固有宽度。
