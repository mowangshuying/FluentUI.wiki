# 主题与 QSS

> **语言：** [English](Guide-05-Theming) | 简体中文

FluentUI 内置**三套主题**：`light`、`dark`、`atomOneDark`。每个控件在 `stylesheet/<theme>/FluXxx.qss` 有独立的 QSS 文件，Gallery 另有页面级 QSS（`FluXxxPage.qss`）。每主题 195 份，共 585 份。

## 主题如何应用

1. `FluThemeUtils::setTheme(FluTheme)` — 切换全局主题，发射 `themeChanged`。
2. 每个控件的 `onThemeChanged()` 调用 `FluStyleSheetUtils::setQssByFileName("FluXxx.qss", this, theme)`。
3. 应用样式并 `style()->polish` 刷新，使属性选择器立即生效。

## QSS 约定

### 类名选择器 + 属性状态

```css
FluToggleButton[toggled=false] { background-color: rgb(251, 251, 251); color: rgb(26, 26, 26); }
FluToggleButton[toggled=true]  { background-color: rgb(0, 90, 158);   color: white; }
```

### 其他要点

- 需要交互反馈的控件使用 `:hover`、`:pressed`、`:disabled` 伪状态。
- Qt 支持子控件的地方使用子控件（但 `FluProgressBar` 已改为 `paintEvent` 自定义绘制，不再用 `QProgressBar::chunk`）。

## 与 WinUI 3 对齐

以下控件已对照官方 `microsoft-ui-xaml` 源码对齐：

| 控件 | 对齐规范 |
|------|----------|
| `FluProgressBar` | 3px 高度、1px 居中轨道、1.5px 条 / 0.5px 轨道圆角、双片不确定动画（2.0s，样条）、Error/Paused 状态（167ms 淡入淡出） |
| `FluToggleButton` | 选中态 = accent 填充；浅色主题文字 `#FFFFFF`，深色 `#000000` |
| `FluToolTip` | 最大宽度 320、1px 边框、4px 圆角、167ms 淡入淡出 |

WinUI3 默认主题资源值：

| 状态 | Light | Dark |
|------|-------|------|
| 轨道 | `#72000000` | `#8BFFFFFF` |
| Accent 填充 | 系统 accent（Light → Dark1） | 系统 accent（Dark → Light2） |
| 选中文字 | `#FFFFFF` | `#000000` |
| Error 填充 | `#792327` | `#FF99A4` |
| Paused 填充 | `#FCE100` | `#FCE100` |

## 修改主题

1. 定位 `stylesheet/<theme>/FluXxx.qss`。
2. 修改该主题的颜色/布局。
3. 保持三套主题结构一致（仅调色板不同）。
4. 若新增 QSS 文件，需在 `controls/CMakeLists.txt` 与 `controls/ControlsQss.qrc` 登记；页面级 QSS 在 `gallery/` 登记。

## Gallery 代码示例

Gallery 的 "View code" 代码面板加载 `code/FluXxxPageCodeN.md`，需在 `gallery/GalleryCode.qrc` 与 `gallery/CMakeLists.txt` 登记。