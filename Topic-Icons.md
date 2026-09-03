# Icons: Segoe Fluent Icons & FluAwesomeType

> **Languages:** English | [简体中文](Topic-Icons-zh-CN)

FluentUI renders icons with the **Segoe Fluent Icons** font (`res/Segoe_Fluent_Icons.ttf`, embedded via qrc) instead of image assets. Every glyph is mapped by the `FluAwesomeType` enum defined in `controls/FluDef.h` — **2300+ icons** in total.

## Using an icon in a button

`FluIconButton` takes one or two `FluAwesomeType` values (the second is shown while pressed/toggled):

```cpp
#include "controls/FluIconButton.h"
#include "controls/FluDef.h"

auto* btn = new FluIconButton(FluAwesomeType::Add, this);          // single icon
auto* btn2 = new FluIconButton(FluAwesomeType::Play,
                               FluAwesomeType::Pause, this);       // normal / pressed icons
btn2->setType(FluAwesomeType::Stop);                               // change at runtime
```

## Other icon-aware controls

| Control | Icon usage |
|---|---|
| [FluIconButton](FluIconButton) | Icon-only button (1 or 2 states) |
| [FluHNavigationIconTextItem](FluHNavigationIconTextItem) / [FluVNavigationIconTextItem](FluVNavigationIconTextItem) | Navigation item with icon + text |
| [FluMSNavigationView](FluMSNavigationView) | `addWidget(FluAwesomeType, text, key, page, position)` registers icon pages |
| [FluDisplayIconBox](FluDisplayIconBox) | Showcase a single icon (used by the Gallery icon page) |
| [FluTimeLineIcon](FluTimeLineIcon) | Timeline node marker |
| [FluSettingsSelectBox](FluSettingsSelectBox) / [FluSettingsLabelBox](FluSettingsLabelBox) | Settings row leading icon |

## Finding an icon name

The enum member names mirror the official Segoe Fluent Icons names (e.g. `FluAwesomeType::Add`, `FluAwesomeType::Save`, `FluAwesomeType::Settings`, `FluAwesomeType::ChevronDown`). Browse all available icons on the **Icon page of the Gallery** (`Gallery.exe`), which renders every glyph via `FluDisplayIconBox`.

## Notes

- The icon font is drawn with the control's foreground color and follows theme changes automatically.
- Emoji glyphs are also supported where controls accept `FluEmoijType` (e.g. `FluDisplayIconBox`).
