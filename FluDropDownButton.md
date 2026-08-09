# FluDropDownButton

> **Languages:** English | [简体中文](FluDropDownButton-zh-CN)

## Overview

`FluDropDownButton` is a Fluent Design drop-down button control. It inherits from `FluWidget` (not `QPushButton`) and composes two internal `QPushButton` children — a text button and a chevron-down icon button — along with a `FluMenu` that appears below the button on click.

Key features:

- Displays text and/or icon on the main button face.
- Clicking the button opens a `FluMenu` positioned at the bottom-left of the control.
- Menu items can be plain text, icon+text (Fluent icon), or icon+text (QIcon).
- Automatically updates chevron icon and text icon on theme change.
- `setEnabled()` propagates to both internal child buttons.

Default fixed height is **30 px**; width is layout-driven (use `setFixedWidth()` to set explicitly).

## Usage

### Simple drop-down with text items

```cpp
#include "controls/FluDropDownButton.h"

auto dropBtn = new FluDropDownButton(this);
dropBtn->setFixedWidth(78);
dropBtn->setText("Email");
dropBtn->addTextItem("Send");
dropBtn->addTextItem("Reply");
dropBtn->addTextItem("Reply All");
```

### Drop-down with Fluent icons

```cpp
auto dropBtn = new FluDropDownButton(this);
dropBtn->setFixedWidth(90);
dropBtn->setIcon(FluAwesomeType::Mail);
dropBtn->addIconTextItem(FluAwesomeType::Send, "Send");
dropBtn->addIconTextItem(FluAwesomeType::MailReply, "Reply");
dropBtn->addIconTextItem(FluAwesomeType::MailReplyAll, "Reply All");
```

### Responding to menu action selections

```cpp
auto dropBtn = new FluDropDownButton(this);
dropBtn->setText("Actions");
auto* sendAction = new FluAction("Send");
auto* replyAction = new FluAction("Reply");

// Access the internal menu to connect to action triggers
connect(sendAction, &FluAction::triggered, this, []() {
    qDebug() << "Send triggered";
});
```

> **Note**: `addTextItem()` and `addIconTextItem()` create `FluAction` objects internally. To respond to individual menu item selections, you need to add `QAction`/`FluAction` instances manually to the menu or connect after adding items. The `clicked()` signal fires when the button area itself is clicked (which also opens the menu).

### Disable the drop-down button

```cpp
dropBtn->setEnabled(false);
```

## API

### Constructors

| Signature | Description |
|---|---|
| `FluDropDownButton(QWidget *parent = nullptr)` | Creates a drop-down button with empty text and a chevron-down icon. |

### Methods

| Method | Description |
|---|---|
| `QPushButton* getTextButton()` | Returns the internal text button widget. |
| `QPushButton* getIconButton()` | Returns the internal chevron icon button widget. |
| `void setText(QString text)` | Sets the text displayed on the main button face. |
| `void setIcon(FluAwesomeType type)` | Sets a Fluent icon on the text button (18 × 18 px). |
| `void setIcon(QIcon icon)` | Sets a QIcon on the text button (18 × 18 px). |
| `void setSvgPath(QString svgLightPath, QString svgDarkPath)` | Sets separate SVG icon paths for light and dark themes. |
| `void addTextItem(QString text)` | Adds a plain text item to the drop-down menu. |
| `void addIconTextItem(FluAwesomeType type, QString text)` | Adds an icon+text item with a Fluent icon to the menu. |
| `void addIconTextItem(QIcon type, QString text)` | Adds an icon+text item with a QIcon to the menu. |
| `void setEnabled(bool enabled)` | Enables/disables the control and both internal buttons. |

### Signals

| Signal | Description |
|---|---|
| `void clicked()` | Emitted when the button area is clicked (also triggers menu display). |

### Public Slots

| Slot | Description |
|---|---|
| `void onThemeChanged()` | Reloads QSS and refreshes chevron/text icons for the new theme. |

### Protected Members

| Member | Type | Description |
|---|---|---|
| `m_textButton` | `QPushButton*` | The main text-area button. |
| `m_iconButton` | `QPushButton*` | The chevron-down dropdown trigger button. |
| `m_menu` | `FluMenu*` | The popup menu displayed on click. |
| `m_mainLayout` | `QHBoxLayout*` | Internal layout holding the two buttons. |

## Styling / QSS

`FluDropDownButton` loads `FluDropDownButton.qss` via `FluStyleSheetUtils::setQssByFileName()` on construction and on theme change. The QSS file lives in `stylesheet/{light,dark,atomOneDark}/FluDropDownButton.qss`.

On theme change, `onThemeChanged()` also:

- Refreshes the chevron-down icon with the correct theme color.
- If a text icon (`FluAwesomeType`) is set, refreshes it with the matching theme variant.
- If SVG paths are set, loads the appropriate SVG for the current theme.

## Notes

- `FluDropDownButton` inherits from `FluWidget` (which is a `QWidget`), **not** from `QPushButton`. It composes two internal `QPushButton` children.
- The menu appears at `rect().bottomLeft()` mapped to global coordinates, offset 3 px downward.
- `mouseReleaseEvent` emits `clicked()`, which in turn triggers the internal slot that calls `m_menu->exec()`. If the menu has no actions, it will not appear.
- The internal `FluMenu` uses `exec()` (modal popup), so it blocks until the user selects an item or clicks outside.
- Use `getTextButton()` to add custom signal connections to the text area specifically.
- `setFixedWidth()` should be called to set a reasonable width, as the control does not auto-size to content.
