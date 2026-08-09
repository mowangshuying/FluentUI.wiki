# FluVNavigationView（侧栏导航视图）

> **语言：** [English](FluVNavigationView) | 简体中文

## 概述

`FluVNavigationView` 是一个垂直（侧栏）导航控件，按照 WinUI NavigationView 的侧栏模式实现，派生自 `FluWidget`。FluentUI Gallery 用它作为主容器，在左侧切换 59 个示例页面。

控件内置三段式布局：

- **顶部区**：可收起的汉堡菜单按钮（`FluVNavigationMenuItem`）+ 自动补全搜索框（`FluVNavigationSearchItem`）。
- **中区**：可滚动的 `FluVNavigationIconTextItem` 列表（主列表）。
- **底部区**：通常用于放置 `FluVNavigationSettingsItem`。

主要行为特性：

- **收起/展开动画**：点击汉堡按钮，视图以 250 ms 的 EaseOut 动画从 `viewWidth`（默认 300 px）收缩到 40 px（仅图标），反之亦然。收起时文字标签隐藏，展开时恢复。
- **内置搜索**：搜索框针对每个项的标签做自动补全，选中结果时发射 `searchKeyChanged(QString key)`。
- **深层层级项**：项可以包含子项，形成树状结构；点击父项时，展开态下原位展开子项，收起态下弹出飞出的子菜单。
- **按 key 分发**：每一项都有唯一 `key`；用户切换项时，视图发射 `keyChanged(QString key)` 信号。

## 用法

最小可编译示例（参考 Gallery 的 `makeBasicInputVNavItem` / `makeSettingsVNavItem`）：

```cpp
#include "../controls/FluVNavigationView.h"
#include "../controls/FluVNavigationIconTextItem.h"
#include "../controls/FluVNavigationSettingsItem.h"
#include "../controls/FluStackedLayout.h"

auto *vNavView = new FluVNavigationView(this);
vNavView->setViewWidth(300);

// 1. 在中区（可滚动）添加顶层项
vNavView->insertIconTextItem(FluAwesomeType::Home, tr("Home"), "HomePage");
vNavView->insertIconTextItem(FluAwesomeType::CheckboxComposite, tr("Basic input"), "BasicInputPage");

// 2. 通过父项 key 添加子项
vNavView->insertIconTextItem(FluAwesomeType::None, tr("Button"), "ButtonPage", "BasicInputPage");
vNavView->insertIconTextItem(FluAwesomeType::None, tr("CheckBox"), "CheckBoxPage", "BasicInputPage");

// 3. 在底部区添加设置项
auto *settingsItem = new FluVNavigationSettingsItem(FluAwesomeType::Settings, tr("Setting"), this);
settingsItem->setKey("SettingPage");
vNavView->addItemToBottomLayout(settingsItem);
connect(settingsItem, &FluVNavigationSettingsItem::itemClicked,
        this, [stackedLayout]() { stackedLayout->setCurrentWidget("SettingPage"); });

// 4. 所有项添加完毕后，构建搜索索引
vNavView->updateSearchKeys();

// 5. 连接页面切换
auto *stackedLayout = new FluStackedLayout;
connect(vNavView, &FluVNavigationView::keyChanged,
        this, [stackedLayout](QString key) { stackedLayout->setCurrentWidget(key); });
connect(vNavView, &FluVNavigationView::searchKeyChanged,
        this, [stackedLayout](QString key) { stackedLayout->setCurrentWidget(key); });
```

### 程序化切换收起/展开

```cpp
if (vNavView->isLong())
    vNavView->collapseView();   // 立刻收缩到仅图标宽度
else
    vNavView->expandView();     // 立刻展开到 viewWidth
```

带 250 ms 动画的切换（汉堡按钮实际调用的函数）：

```cpp
vNavView->onMenuItemClicked();
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluVNavigationView(QWidget *parent = nullptr)` | 创建视图。默认 `viewWidth` 为 300 px，默认 `isLong` 为 `true`。 |

### 添加项

| 方法 | 说明 |
|---|---|
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key)` | 向 **中区（可滚动）** 添加项，返回创建的 `FluVNavigationIconTextItem *`。 |
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key, const QString &parentItemKey)` | 将以 `parentItemKey` 标识的项作为父项挂载子项。父项未找到或不是 IconText 类型则返回 `nullptr`。 |
| `addItemToTopLayout(QWidget *item)` | 向顶部区添加任意控件（位于搜索框之上）。 |
| `addItemToMidLayout(QWidget *item)` | 向中区滚动容器添加控件（内部会强转为 `FluVNavigationIconTextItem`）。常规 图标+文字 项请优先使用 `insertIconTextItem`。 |
| `addItemToBottomLayout(QWidget *item)` | 向底部固定区添加控件（用于设置等项）。内部会强转为 `FluVNavigationItem`。 |

### 查询项

| 方法 | 说明 |
|---|---|
| `getItemByKey(QString key)` | 通过 key 查找任一项（包括子项）。 |
| `getItemByText(QString text)` | 通过可见标签文本查找（搜索框内部使用）。 |
| `getAllItems()` | 返回所有项的扁平列表（顶/中/底 + 递归子项）。 |
| `getAllItemsKeys()` | 仅返回 key。 |
| `getAllItemsTexts()` | 仅返回可见标签文本（仅 IconText 与 Settings 项）。 |

### 收起 / 展开

| 方法 | 说明 |
|---|---|
| `expandView()` | 立刻显示所有标签，将项宽度拉伸到 `viewWidth`。 |
| `collapseView()` | 立刻隐藏标签，将项宽度收缩到 40 px。 |
| `collapseDownView()` | 程序化展开态下收起所有已展开的父项（动画收缩前调用）。 |
| `onMenuItemClicked()` *（槽）* | 带 250 ms 动画的切换——汉堡按钮的行为。 |
| `isLong()` / `setLong(bool)` | 视图当前是否处于"展开 / 标签可见"模式。 |
| `setViewWidth(int width)` | 设置展开宽度，并据此重新布局所有项。 |
| `getViewWidth()` | 返回当前展开宽度。 |
| `calcViewWidthByIsLong()` | 收起态返回 `40 + margins`，展开态返回 `viewWidth`。 |

### 搜索框

| 方法 | 说明 |
|---|---|
| `updateSearchKeys()` | 所有项添加完成后必须调用，搜索框才能正常自动补全。 |
| `hideSearchItem()` / `showSearchItem()` | 隐藏/显示内置搜索框。 |

### 菜单按钮

| 方法 | 说明 |
|---|---|
| `hideMenuItem()` / `showMenuItem()` | 隐藏/显示内置汉堡按钮。 |
| `setOnlyCollapseView(bool hideMenuAndSearch)` | 强制收起，并可选择同步隐藏菜单按钮和搜索框。 |

### 项状态

| 方法 | 说明 |
|---|---|
| `clearAllItemsSelectState()` | 取消所有项选中。 |
| `updateAllItemsStyleSheet()` | 对所有项重新应用 QSS。 |

### 信号

| 信号 | 说明 |
|---|---|
| `keyChanged(QString key)` | 用户点击某个导航项、需切换页面时发射。 |
| `searchKeyChanged(QString key)` | 用户在搜索框自动补全列表中选中结果时发射。 |

### 相关项类

| 类 | 作用 |
|---|---|
| `FluVNavigationItem` | 基类；持有 `key`、`itemType`、`state`（Expanding/Collapsed 等）、`isLong`。 |
| `FluVNavigationIconTextItem` | 可点击的 图标+文字 项（层级化），发射 `itemClicked()`，支持 `addItem(...)`。 |
| `FluVNavigationSettingsItem` | 设置风格项，通过 `addItemToBottomLayout` 放入底部区，发射 `itemClicked()`。 |
| `FluVNavigationMenuItem` | 汉堡按钮（视图内部管理）。 |
| `FluVNavigationSearchItem` | 自动补全搜索框（视图内部管理）。 |
| `FluVNavigationFlyIconTextItem` | 视图收起时，点击含子项的父项时弹出的飞出子菜单容器。 |

## 样式 / QSS

视图会为自身及子控件加载 QSS，自带三套主题变体：

| 文件 | 作用对象 |
|---|---|
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationView.qss` | 容器——背景色及内部滚动条样式（对象名 `#widget1`、`#widget2`、`#widget3`、`#srollArea`）。 |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationIconTextItem.qss` | 每个列表项（悬停/选中/按下指示器）。 |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationMenuItem.qss` | 汉堡按钮。 |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationSearchItem.qss` | 自动补全搜索框。 |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationSettingsItem.qss` | 底部设置项。 |
| `stylesheet/{light,dark,atomOneDark}/FluVNavigationFlyIconTextItem.qss` | 飞出子菜单容器。 |

QSS 在构造时通过 `FluStyleSheetUtils::setQssByFileName("FluVNavigationView.qss", this, theme)` 自动应用。主题切换后如需手动刷新：

```cpp
vNavView->updateAllItemsStyleSheet();
// 每个 FluVNavigationIconTextItem 也会自动响应 FluThemeUtils::themeChanged
```

亮色主题下侧栏背景色为 `rgb(243, 243, 243)`；内置垂直滚动条宽度为 4 px，轨道透明。

## 注意事项

- **所有项添加完毕后必须调用 `updateSearchKeys()`**，否则搜索框补全列表为空。
- `collapseView()` 是立刻收起；如需动画过渡请改用 `onMenuItemClicked()`（内部是 250 ms 的 `QPropertyAnimation`，作用于 `FluValueObject::value`）。
- **只有叶子项会发射 `keyChanged`**。点击父项时，展开态原位展开子项，收起态打开飞出菜单，选中信号直到点到叶子项才真正发射。
- `SettingsItem` 是与 `IconTextItem` 不同的类，位于底部区，发射自己的 `itemClicked()` 信号，需要手动连接到 `stackedLayout->setCurrentWidget(...)`。
- 项的 key 必须在整个层级结构中唯一——`getItemByKey` 只返回首个匹配项。
- `setViewWidth(int)` 是调整侧栏宽度的正确方式，它会自动重新布局所有项。
- 把 `FluVNavigationView` 嵌入布局时，程序化切换收起/展开后应调用 `setFixedWidth(m_vNavView->calcViewWidthByIsLong())`，以保持父布局一致。
- 视图返回的是 `std::vector<FluVNavigationItem *>`（而非 `QList`）——这与代码库 C++17 STL 优先的其它接口保持一致。
