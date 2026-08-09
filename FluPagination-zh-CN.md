# FluPagination（分页控件）
> **语言：** [English](FluPagination) | 简体中文

## 概述

`FluPagination` 是一个 Fluent Design 风格的分页控件，继承自 `QWidget`。它提供包含首页/上一页/页码/下一页/末页按钮的页码导航栏。控件根据总条目数（每页 10 条）自动计算总页数，并在当前页变化时发出信号。支持配置可见页码按钮数量。

## 用法

### 基本分页

```cpp
#include "controls/FluPagination.h"

// 参数：初始页码、可见按钮数量、总条目数
// 5 个可见页码按钮，200 条数据（共 20 页）
auto pagination = new FluPagination(1, 5, 200, this);
pagination->move(150, 200);

// 连接页码变化信号
connect(pagination, &FluPagination::currentPageChange, this, [](int page) {
    qDebug() << "当前页码：" << page;
});

// 连接数据请求信号（携带页码和每页条目数）
connect(pagination, &FluPagination::requestPage, this, [](int page, int count) {
    qDebug() << "请求第" << page << "页，每页" << count << "条";
    // 加载对应页的数据...
});
```

### 不同按钮数量

```cpp
// 3 个可见页码按钮，200 条数据
auto pagination3 = new FluPagination(1, 3, 200, this);
pagination3->move(150, 200);

// 5 个可见页码按钮，200 条数据
auto pagination5 = new FluPagination(1, 5, 200, this);
pagination5->move(150, 300);

// 7 个可见页码按钮，200 条数据
auto pagination7 = new FluPagination(1, 7, 200, this);
pagination7->move(150, 400);
```

### 响应翻页请求

```cpp
auto pagination = new FluPagination(1, 5, 500, this);

connect(pagination, &FluPagination::requestPage, this, [this](int page, int count) {
    // page: 基于 1 的页码
    // count: 每页条目数（固定 10）
    int offset = (page - 1) * count;
    loadItemsFromDatabase(offset, count);
});
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluPagination(int pageCurrent, int pageButtonCount, int itemCount, QWidget* parent = nullptr)` | 创建分页控件。`pageCurrent`：初始页码（基于 1）。`pageButtonCount`：可见页码按钮数量。`itemCount`：数据总条目数。控件自动计算 `m_pageCount = ceil(itemCount / 10)` 并创建按钮栏。固定高度 40px，固定宽度 500px。 |

### 构造参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `pageCurrent` | `int` | 初始当前页码（基于 1）。 |
| `pageButtonCount` | `int` | 可见页码按钮数量（如 5 表示显示 "1 2 3 4 5"）。 |
| `itemCount` | `int` | 数据总条目数。页数按 `ceil(itemCount / 10)` 计算。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `void updateByPageCurrent()` | 根据当前页和总页数重新计算可见页码按钮，发出 `requestPage` 和 `currentPageChange` 信号。按钮点击时自动调用。 |

### 信号

| 信号 | 说明 |
|------|------|
| `void currentPageChange(int currentPage)` | 当前页变化时发出。`currentPage` 为新的页码（基于 1）。 |
| `void requestPage(int page, int count)` | 翻页时发出。`page` 为请求的页码，`count` 为每页条目数（固定 10）。用于加载对应页的数据。 |

### 公开槽

| 槽 | 说明 |
|----|------|
| `void onThemeChanged()` | 重新加载当前主题的 QSS 样式表。已自动连接到 `FluThemeUtils::themeChanged`。 |

### 内部组件

分页栏由以下按钮类型组成（由 `FluPaginationItem`——`QPushButton` 子类实现）：

| 按钮 | 类型 | 标签 | 行为 |
|------|------|------|------|
| 首页 | `FluPaginationItemType::Begin` | `<<` | 跳转到第 1 页 |
| 上一页 | `FluPaginationItemType::Pre` | `<` | 当前页码减 1 |
| 页码 1-N | `FluPaginationItemType::Num` | 页码数字 | 跳转到对应页 |
| 下一页 | `FluPaginationItemType::Next` | `>` | 当前页码加 1 |
| 末页 | `FluPaginationItemType::End` | `>>` | 跳转到最后一页 |

## 样式 / QSS

控件从当前主题目录加载 `FluPagination.qss`。Light 主题默认值：

```css
FluPagination {
    background-color: transparent;
    border: 1px solid transparent;
}
```

各页码按钮由 `FluPaginationItem.qss` 设置样式，提供：
- 正常状态：透明背景、灰色文字
- 悬停状态：浅色背景高亮
- 选中状态（当前页）：强调色背景

## 注意事项

- **每页条目数固定为 10。** `m_itemPerPage` 在构造函数中设为 10，无法通过公开 API 修改。
- **总页数在构造时计算。** 如果数据集大小发生变化，需要创建新的 `FluPagination` 实例。
- **固定尺寸**：高度 40px，宽度 500px。布局两侧使用弹性间距使按钮居中。
- **按钮数量可能减少**：当 `pageCount < pageButtonCount` 时（页数少于按钮数）。
- 页码按钮作为滑动窗口显示：接近起始页时显示 "1 2 3 4 5"，接近末尾时显示最后 N 页，中间时以当前页为中心。
- `requestPage` 信号是主要集成点——将其连接到数据源以加载对应页的数据。
- `FluPaginationItem` 使用 `checked` 动态属性标记当前页按钮，通过 `style()->polish()` 配合 QSS 属性选择器切换样式。
