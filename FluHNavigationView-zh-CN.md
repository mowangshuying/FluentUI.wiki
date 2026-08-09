# FluHNavigationView（顶部导航视图）

> **语言：** [English](FluHNavigationView) | 简体中文

## 概述

`FluHNavigationView` 是一个水平（顶栏）导航控件，按照 WinUI NavigationView 的水平布局模式实现。它派生自 `FluWidget`，通常置于主窗口顶部，用作切换顶层板块的顶部菜单栏。

控件内部划分为三个区域：**左区**、**中区**（放置 IconText 项）和**右区**。当窗口宽度不足以显示全部中区项时，多余项会自动隐藏到一个内置的 **"More" 溢出按钮**（`FluHNavigationMoreItem`）下，点击后以下拉菜单形式展示隐藏项——即开箱即用的自适应溢出能力。

每个导航项都由一个唯一的 **key**（`QString`）标识；当用户选择不同项时，视图会发射 `keyChanged(QString key)` 信号，语义上对应 WinUI 的 `SelectionChanged`。

## 用法

完整可用示例（基于 Gallery 的 `FluGalleryWindow` 用法）：

```cpp
// MainWindow.h
#pragma once
#include "../controls/FluHNavigationView.h"
#include "../controls/FluHNavigationIconTextItem.h"
#include "../controls/FluStackedLayout.h"
#include <QStackedLayout>

class MyWindow : public QWidget
{
    Q_OBJECT
public:
    MyWindow(QWidget *parent = nullptr) : QWidget(parent)
    {
        auto *mainLayout = new QVBoxLayout(this);
        mainLayout->setContentsMargins(0, 0, 0, 0);
        mainLayout->setSpacing(0);

        // 1. 创建水平导航视图
        m_hNavView = new FluHNavigationView(this);
        m_hNavView->setObjectName("horizontalNavView");

        // 2. 在中区（默认区域）添加顶层项
        m_hNavView->insertIconTextItem(FluAwesomeType::Home, tr("Home"), "HomePage");
        m_hNavView->insertIconTextItem(FluAwesomeType::Design, tr("Design guidance"), "DesignGuidancePage");

        // 3. 通过父项 key 添加子项
        m_hNavView->insertIconTextItem(
            FluAwesomeType::FontSize, tr("Typography"), "TypographyPage", "DesignGuidancePage");
        m_hNavView->insertIconTextItem(
            FluAwesomeType::EmojiTabSymbols, tr("Icons"), "IconsPage", "DesignGuidancePage");

        // 4. 支持深层嵌套——项可以有子项
        m_hNavView->insertIconTextItem(
            FluAwesomeType::Airplane, tr("2.level"), "2.levelPage", "DesignGuidancePage");
        m_hNavView->insertIconTextItem(
            FluAwesomeType::Airplane, tr("3.level1"), "3.level1Page", "2.levelPage");

        // 5. 在右区放置 Settings 项
        m_hNavView->insertIconTextItem(
            FluAwesomeType::Settings, tr("Setting"), "SettingPage",
            FluHNavigationItemPosition::Right);

        mainLayout->addWidget(m_hNavView);

        // 6. 与页面栈联动
        m_stacked = new QStackedLayout;
        m_stacked->addWidget(new QLabel("Home page"));      // "HomePage"
        m_stacked->addWidget(new QLabel("Design page"));    // "DesignGuidancePage"
        mainLayout->addLayout(m_stacked);

        connect(m_hNavView, &FluHNavigationView::keyChanged, this,
                [this](QString key) { /* 根据 key 切换页面 */ Q_UNUSED(key); });
    }

private:
    FluHNavigationView *m_hNavView;
    QStackedLayout     *m_stacked;
};
```

与 `FluStackedLayout` 搭配时，信号处理可以简化为一行：

```cpp
connect(m_hNavView, &FluHNavigationView::keyChanged,
        this, [this](QString key) { m_layout->setCurrentWidget(key); });
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluHNavigationView(QWidget *parent = nullptr)` | 创建空的水平导航视图。默认高度 **40 像素**。 |

### 添加项

| 方法 | 说明 |
|---|---|
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key, FluHNavigationItemPosition pos = Mid)` | 向三个区域之一（`Left` / `Mid` / `Right`）添加顶层 图标+文字 项，返回新创建的 `FluHNavigationIconTextItem *`。 |
| `insertIconTextItem(FluAwesomeType type, const QString &text, const QString &key, const QString &parentItemKey)` | 将以 `parentItemKey` 标识的项作为父项，挂载子项。父项未找到则返回 `nullptr`。 |
| `addItemToLayout(QWidget *item, FluHNavigationItemPosition pos)` | 把任意控件放到指定区域（适用于非 IconText 项，例如左右区的自定义控件）。 |

### 查询项

| 方法 | 说明 |
|---|---|
| `getItemByKey(const QString &key)` | 在所有项（顶层 + 子项）及右区递归查找 `key` 对应的项。 |
| `getLastSelectedItem()` / `setLastSelectedItem(FluHNavigationItem *item)` | 读取/设置当前选中的项。 |
| `getHideItems()` | 返回被 "More" 溢出按钮隐藏的中区项列表。 |

### 项状态

| 方法 | 说明 |
|---|---|
| `clearAllItemsSelectState()` | 取消所有项的选中态（包括溢出项）。 |
| `updateAllItemsStyleSheet()` | 对所有项重新应用 QSS——主题切换后调用。 |
| `setFlyIconTextItem(FluHNavigationFlyIconTextItem *)` / `getFlyIconTextIcon()` | 管理下拉子菜单容器。 |

### 项位置枚举

```cpp
enum class FluHNavigationItemPosition { Left, Mid, Right };
```

### 信号

| 信号 | 说明 |
|---|---|
| `keyChanged(QString key)` | 用户选中某个导航项时发射。`key` 即 `insertIconTextItem` 设置的标识。 |

### 相关项类

- `FluHNavigationItem`：抽象基类，保存 `key`、`parentView`、`itemType`（`Menu` / `IconText` / `Split` / `Search` / `Setting`）。
- `FluHNavigationIconTextItem`：可点击的 图标+文字 项；发射 `itemClicked()`，支持通过 `addItem(...)` 嵌套子项。
- `FluHNavigationMoreItem`：自动管理的 `…` 溢出按钮。
- `FluHNavigationFlyIconTextItem`：当点击含子项的父项时弹出的下拉子菜单容器。

## 样式 / QSS

视图会为自身及每个子项加载 QSS，内置三套主题：

| 文件 | 作用对象 |
|---|---|
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationView.qss` | 容器本身（默认背景透明）。 |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationIconTextItem.qss` | 子项（选中/悬停/按下/指示器形态）。 |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationFlyIconTextItem.qss` | 下拉子菜单容器。 |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationMoreItem.qss` | `…` 溢出按钮。 |
| `stylesheet/{light,dark,atomOneDark}/FluHNavigationSettingsItem.qss` | 可选的 Settings 项变体。 |

QSS 在构造函数中通过 `FluStyleSheetUtils::setQssByFileName(...)` 自动加载。主题切换后如需强制刷新：

```cpp
m_hNavView->updateAllItemsStyleSheet();
```

## 注意事项

- 默认固定高度为 **40 像素**；触发溢出行为的是宽度变化。
- **溢出行为是自动的**：在 `resizeEvent` 中，无法容纳到中区的项目会被隐藏并进入 `m_hideItems`，再由 `FluHNavigationMoreItem` 以弹出菜单方式呈现。
- **key 必须唯一**——`getItemByKey` 返回首个匹配项。
- 父子插入：当父项拥有子项时，点击父项会弹出 `FluHNavigationFlyIconTextItem` 子菜单而不是发射 `keyChanged`；只有叶子项才会最终发出 `keyChanged` 信号。
- 若需要在页面底部放置设置项风格条目，可使用 `FluHNavigationSettingsItem` 并通过 `addItemToLayout(widget, FluHNavigationItemPosition::Right)` 插入。
- 与 `FluVNavigationView` 不同，水平视图**没有内置展开/收起动画**，仅随父控件一起缩放。
- `keyChanged` 在 **视图层级** 发射（不是每个项都发射），因此只需建立一个信号连接即可驱动页面切换。
