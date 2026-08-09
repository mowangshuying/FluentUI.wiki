# FluListView（列表视图）
> **语言：** [English](FluListView) | 简体中文

## 概述

`FluListView` 是一个 Fluent Design 风格的列表视图控件，继承自 `QListWidget`。它提供垂直滚动的条目集合，支持自定义 ItemDelegate 绘制、悬停高亮、选中指示器和平滑滚动（通过 `FluScrollDelegate`），并且自动响应主题切换。

## 用法

### 基本列表

```cpp
#include "controls/FluListView.h"

// 创建列表视图并添加字符串条目
FluListView* listView = new FluListView;
listView->setFixedSize(350, 400);

listView->addItem("Kendall Collins");
listView->addItem("Henry Ross");
listView->addItem("Vance DeLeon");
listView->addItem("Victoria Burke");
listView->addItem("Amber Rodriguez");
listView->addItem("Amari Rivera");
listView->addItem("Jessie lrwin");
listView->addItem("Quinn Campbell");
listView->addItem("Olivia Wilson");
listView->addItem("Ana Bowman");
listView->addItem("Shawn Hughes");
listView->addItem("Oscar Ward");
listView->addItem("Madison Butler");
listView->addItem("Graham Barnes");
listView->addItem("Anthony lvanov");
listView->addItem("Michael peltier");
```

### 自定义 Widget 条目

```cpp
// 使用 QListWidget API 添加自定义 Widget 条目
FluListView* listView = new FluListView;

QListWidgetItem* item = new QListWidgetItem;
listView->addItem(item);

QWidget* widget = new QWidget;
auto hLayout = new QHBoxLayout(widget);
hLayout->addWidget(new QLabel("自定义条目"));
hLayout->addWidget(new QPushButton("操作"));

item->setSizeHint(widget->sizeHint());
listView->setItemWidget(item, widget);
```

### 无边框变体

```cpp
FluListView* listView = new FluListView;
listView->setNoBorder(true);  // 通过 QSS 属性选择器移除边框
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluListView(QWidget* parent = nullptr)` | 创建 FluListView 实例，自动初始化 ItemDelegate、ScrollDelegate 及主题连接。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `void setNoBorder(bool b)` | 设置 `noBorder` 动态属性，通过 QSS 属性选择器 `[noBorder=true]` 移除边框。 |

### QSS 属性（Q_PROPERTY）

| 属性 | 类型 | 说明 |
|------|------|------|
| `backgroundColorEx` | `QColor` | 列表项背景颜色 |
| `hoverColorEx` | `QColor` | 悬停高亮颜色 |
| `indicatorColorEx` | `QColor` | 选中指示器颜色 |
| `textColorEx` | `QColor` | 列表项文字颜色 |

### 公开槽

| 槽 | 说明 |
|----|------|
| `void onThemeChanged()` | 重新加载当前主题的 QSS 样式表，已自动连接到 `FluThemeUtils::themeChanged`。 |

### 继承自 QListWidget

所有标准 `QListWidget` 方法均可使用：`addItem()`、`insertItem()`、`takeItem()`、`itemAt()`、`count()`、`setCurrentItem()`、`selectedItems()`、`setItemWidget()` 等。

## 样式 / QSS

控件从当前主题目录加载 `FluListView.qss`。Light 主题默认值：

```css
FluListView {
    background-color: rgb(243, 243, 243);
    border: 1px solid rgb(146, 146, 146);
    qproperty-backgroundColorEx: rgb(243, 243, 243);
    qproperty-hoverColorEx: rgb(234, 234, 234);
    qproperty-indicatorColorEx: rgb(0, 90, 158);
    qproperty-textColorEx: black;
}

FluListView[noBorder=true] {
    border: 1px solid transparent;
}
```

自定义条目绘制由 `FluListViewItemDelegate` 负责，它读取 QSS 属性用于悬停/选中/文字颜色。

## 注意事项

- 控件已自动连接到 `FluThemeUtils::themeChanged` 并在主题切换时重新加载 QSS，无需手动连接。
- 内部使用了 `FluScrollDelegate` 实现平滑的 Fluent 风格滚动条行为。
- 条目绘制完全由 `FluListViewItemDelegate` 处理；不要设置自定义 delegate，除非你打算完全替换 Fluent 样式。
- `noBorder` 属性使用 Qt 动态属性机制——调用 `setNoBorder(true)` 后，QSS 选择器 `FluListView[noBorder=true]` 通过 `style()->polish()` 生效。
