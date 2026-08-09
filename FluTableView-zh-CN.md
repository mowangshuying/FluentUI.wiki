# FluTableView（表格视图）
> **语言：** [English](FluTableView) | 简体中文

## 概述

`FluTableView` 是一个 Fluent Design 风格的表格视图控件，继承自 `QTableWidget`。它提供灵活的行列数据展示方式，支持自定义 ItemDelegate 绘制、悬停/按下行高亮、只读列和平滑滚动。控件自动配置了整行选择、交替行颜色和 Fluent 风格表头。

## 用法

### 基本表格

```cpp
#include "controls/FluTableView.h"

auto tableView = new FluTableView(this);
tableView->setWordWrap(false);
tableView->setColumnCount(3);

// 设置表头
QStringList header;
header << "序号" << "时间" << "内容";
tableView->setHorizontalHeaderLabels(header);

// 配置列宽
tableView->horizontalHeader()->setSectionResizeMode(QHeaderView::Fixed);
tableView->setColumnWidth(0, 60);
tableView->setColumnWidth(1, 200);
tableView->horizontalHeader()->setSectionResizeMode(2, QHeaderView::Stretch);

// 隐藏垂直表头，启用交替行颜色
tableView->setAlternatingRowColors(true);
tableView->verticalHeader()->setVisible(false);

// 设置第 0 列为只读（不可编辑）
tableView->setReadOnlySet({0});

// 插入 100 行数据
for (int i = 0; i < 100; i++)
{
    int nRowCount = tableView->rowCount();
    tableView->insertRow(nRowCount);

    auto item1 = new QTableWidgetItem(QString::asprintf("%d", i + 1));
    tableView->setItem(i, 0, item1);

    auto item2 = new QTableWidgetItem(QString::asprintf("2024/10/14 06:28"));
    tableView->setItem(i, 1, item2);

    auto item3 = new QTableWidgetItem(QString::asprintf("测试数据行内容"));
    tableView->setItem(i, 2, item3);
}
```

### 只读列

```cpp
// 将第 0 列和第 1 列标记为只读（单元格无法进入编辑模式）
tableView->setReadOnlySet({0, 1});

// 判断某列是否只读
bool readOnly = tableView->judgeReadOnlyCol(0);  // true
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluTableView(QWidget* parent = nullptr)` | 创建 FluTableView 实例，自动配置鼠标追踪、交替行颜色、整行选择、ItemDelegate、ScrollDelegate、隐藏网格和主题连接。默认行高 38px。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `void setCurrentCell(int row, int column)` | 设置当前单元格，重写 `QTableWidget::setCurrentCell`。 |
| `void setCurrentCell(int row, int column, QItemSelectionModel::SelectionFlags command)` | 带选择标志设置当前单元格。 |
| `void setHoverRow(int row)` | 设置当前悬停行用于高亮绘制（传 -1 清除）。 |
| `void setPressedRow(int row)` | 设置当前按下行用于高亮绘制。 |
| `void setSelectedRows(std::list<QModelIndex> indexList)` | 设置已选中行的模型索引列表，供 delegate 绘制使用。 |
| `std::set<int> getReadOnlySet()` | 返回只读列索引集合。 |
| `bool judgeReadOnlyCol(int col)` | 判断指定列是否属于只读集合。 |
| `void setReadOnlySet(std::set<int> readOnlySet)` | 设置只读列索引集合。 |
| `void setItemDelegate(FluTableItemDelegate* delegate)` | 替换 ItemDelegate。注意：先将 Qt 视图 delegate 重置为 `m_tableItemDelegate`。 |
| `void selectRow(int row)` | 选中指定行并更新 delegate 的已选中行列表。 |
| `void clearSelection()` | 清除选择并更新已选中行列表。 |
| `void setCurrentIndex(QModelIndex index)` | 设置当前模型索引并更新已选中行列表。 |
| `void updateSelectedRows()` | 从当前 Qt 选择同步 delegate 的已选中行列表。 |

### 公开槽

| 槽 | 说明 |
|----|------|
| `void onThemeChanged()` | 重新加载当前主题的 QSS 样式表。 |

### 继承自 QTableWidget / QTableView

所有标准 `QTableWidget` 和 `QTableView` 方法均可使用：`setColumnCount()`、`setRowCount()`、`insertRow()`、`setItem()`、`setHorizontalHeaderLabels()`、`horizontalHeader()`、`verticalHeader()`、`setSelectionBehavior()` 等。

## 样式 / QSS

控件从当前主题目录加载 `FluTableView.qss`。Light 主题默认值：

```css
QTableView {
    background: rgb(249, 249, 249);
    outline: none;
    border: 1px solid rgb(200, 200, 200);
    border-right: 0px;
    selection-background-color: rgb(249, 249, 249);
    alternate-background-color: rgb(249, 249, 249);
}

QTableView::item {
    background: transparent;
    border-right: 1px solid rgb(200, 200, 200);
    border-bottom: 1px solid rgb(200, 200, 200);
    padding-left: 16px;
    padding-right: 16px;
    height: 35px;
}

QHeaderView::section {
    background-color: transparent;
    color: black;
    padding-left: 5px;
    padding-right: 5px;
    border: 1px solid rgb(200, 200, 200);
}
```

行悬停/按下/选中的自定义绘制由 `FluTableItemDelegate` 处理，而非 QSS。

## 注意事项

- 构造函数中已调用 `setShowGrid(false)`，网格线由 ItemDelegate 绘制替代。
- 默认选择行为为 `QTableWidget::SelectRows`——整行选中。
- 默认垂直表头行高 38px；默认表头缩放模式为 `QHeaderView::Stretch`。
- 已启用 `setMouseTracking(true)`，无需点击即可响应悬停高亮。
- 只读列功能（`setReadOnlySet`）在 delegate 层将指定列标记为不可编辑。
- 内部使用了 `FluScrollDelegate` 实现平滑的 Fluent 风格滚动条行为。
- 在 `leaveEvent` 中会自动调用 `setHoverRow(-1)` 清除悬停高亮。
