# FluTreeView（树视图）
> **语言：** [English](FluTreeView)  | 简体中文

## 概述

`FluTreeView` 是一个 Fluent Design 风格的树视图控件，继承自 `QTreeWidget`。它提供可展开/折叠节点的层次列表，支持自定义 ItemDelegate 绘制、三态复选框、分支绘制和平滑滚动，并自动响应主题切换。

## 用法

### 带复选框的基本树

```cpp
#include "controls/FluTreeView.h"

auto treeView = new FluTreeView;
treeView->setHeaderHidden(true);
treeView->setColumnCount(1);

// 创建父级条目并设置复选框标志
auto workDocumentsItem = new QTreeWidgetItem({"工作文档"});
workDocumentsItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
workDocumentsItem->setCheckState(0, Qt::Unchecked);

// 创建子条目
auto specItem = new QTreeWidgetItem({"功能规格说明"});
specItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
specItem->setCheckState(0, Qt::Unchecked);

auto scheduleItem = new QTreeWidgetItem({"功能排期"});
scheduleItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
scheduleItem->setCheckState(0, Qt::Unchecked);

auto planItem = new QTreeWidgetItem({"项目总计划"});
planItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
planItem->setCheckState(0, Qt::Unchecked);

// 构建层级
workDocumentsItem->addChild(specItem);
workDocumentsItem->addChild(scheduleItem);
workDocumentsItem->addChild(planItem);

treeView->addTopLevelItem(workDocumentsItem);
treeView->setFixedWidth(400);
```

### 多级树与拖拽

```cpp
auto treeView = new FluTreeView;
treeView->setHeaderHidden(true);
treeView->setColumnCount(1);

// 顶级：个人文档
auto personalItem = new QTreeWidgetItem({"个人文档"});
personalItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
personalItem->setCheckState(0, Qt::Unchecked);

// 二级
auto homeItem = new QTreeWidgetItem({"装修联系信息"});
homeItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
homeItem->setCheckState(0, Qt::Unchecked);

// 三级（嵌套）
auto paintItem = new QTreeWidgetItem({"油漆配色方案"});
paintItem->setFlags(Qt::ItemIsSelectable | Qt::ItemIsUserCheckable
    | Qt::ItemIsEnabled | Qt::ItemIsAutoTristate);
paintItem->setCheckState(0, Qt::Unchecked);

homeItem->addChild(paintItem);
personalItem->addChild(homeItem);
treeView->addTopLevelItem(personalItem);

// 启用拖拽
treeView->setDragEnabled(true);
treeView->setAcceptDrops(true);
treeView->setDragDropMode(QAbstractItemView::InternalMove);
```

### 自定义颜色

```cpp
treeView->setIndicatorColorEx(QColor(0, 90, 158));
treeView->setBackgroundColorEx(QColor(243, 243, 243));
treeView->setTextColorEx(QColor(Qt::black));
treeView->setCheckedBrushColorEx(QColor(0, 90, 158));
treeView->setCheckedPenColorEx(QColor(0, 90, 158));
treeView->setUnCheckedBrushColorEx(QColor(243, 243, 243));
treeView->setUnCheckedPenColorEx(QColor(0, 0, 0, 128));
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluTreeView(QWidget* parent = nullptr)` | 创建 FluTreeView 实例，自动初始化 ItemDelegate、ScrollDelegate、图标尺寸（16x16）、表头对齐和主题连接。 |

### QSS 属性（Q_PROPERTY）

| 属性 | 类型 | 说明 |
|------|------|------|
| `indicatorColorEx` | `QColor` | 选中/分支指示器颜色 |
| `backgroundColorEx` | `QColor` | 条目背景颜色（用于悬停/选中绘制） |
| `textColorEx` | `QColor` | 条目文字颜色 |
| `unCheckedPenColorEx` | `QColor` | 未选中时复选框边框颜色 |
| `unCheckedBrushColorEx` | `QColor` | 未选中时复选框填充颜色 |
| `checkedPenColorEx` | `QColor` | 选中时复选框边框颜色 |
| `checkedBrushColorEx` | `QColor` | 选中时复选框填充颜色 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `void drawBranches(QPainter* painter, const QRect& rect, const QModelIndex& index) const` | 自定义分支绘制，水平偏移 16px 后委托给 `QTreeWidget::drawBranches()`。 |

### 公开槽

| 槽 | 说明 |
|----|------|
| `void onThemeChanged()` | 重新加载当前主题的 QSS 样式表。 |

### 继承自 QTreeWidget

所有标准 `QTreeWidget` 方法均可使用：`addTopLevelItem()`、`insertTopLevelItem()`、`topLevelItem()`、`topLevelItemCount()`、`setHeaderHidden()`、`expandAll()`、`collapseAll()`、`setColumnCount()` 等。

`QTreeWidgetItem` API：`addChild()`、`setFlags()`、`setCheckState()`、`setText()`、`setIcon()`、`setExpanded()` 等。

## 样式 / QSS

控件从当前主题目录加载 `FluTreeView.qss`。Light 主题默认值：

```css
FluTreeView {
    background-color: rgb(243, 243, 243);
    border: 1px solid rgb(229, 229, 229);
    qproperty-indicatorColorEx: rgb(0, 90, 158);
    qproperty-backgroundColorEx: rgba(0, 0, 0, 0.078);
    qproperty-textColorEx: black;
    qproperty-unCheckedPenColorEx: rgba(0, 0, 0, 0.5);
    qproperty-unCheckedBrushColorEx: rgb(243, 243, 243);
    qproperty-checkedPenColorEx: rgb(0, 90, 158);
    qproperty-checkedBrushColorEx: rgb(0, 90, 158);
    outline: none;
}

FluTreeView::item {
    color: black;
    background-color: transparent;
    height: 36px;
    border-radius: 4px;
    margin-top: 4px;
    padding-left: 24px;
}

FluTreeView::indicator {
    width: 18px;
    height: 18px;
    border-radius: 5px;
    border: none;
    background-color: transparent;
}

/* 分支图标按主题区分 */
QTreeView::branch:closed:has-children {
    image: url("../res/ControlResImages/ChevronRight-Light.png");
}
QTreeView::branch:open:has-children {
    image: url("../res/ControlResImages/ChevronDown-Light.png");
}
```

自定义条目绘制（悬停、选中、复选框）由 `FluTreeViewItemDelegate` 负责。

## 注意事项

- 控件已自动连接到 `FluThemeUtils::themeChanged`，无需手动连接。
- 对父级条目使用 `Qt::ItemIsAutoTristate` 标志可获得自动三态复选框行为（父级状态反映子级勾选状态）。
- 构造函数中已设置 `setIconSize(QSize(16, 16))`，如需可调用 `setIconSize()` 覆盖。
- 分支图片（Chevron 图标）按主题区分，从 `res/ControlResImages/` 加载。
- `drawBranches()` 在委托给 `QTreeWidget::drawBranches()` 前应用 16px 水平偏移。
- 可通过 `setDragEnabled(true)` + `setAcceptDrops(true)` + `setDragDropMode(QAbstractItemView::InternalMove)` 启用拖拽排序。
- 内部使用了 `FluScrollDelegate` 实现平滑的 Fluent 风格滚动条行为。
