# Python 绑定

> **语言：** [English](Guide-06-Python-Bindings) | 简体中文

FluentUI 可构建为 **PySide6** 模块（通过 Shiboken6），让你在 Python 中使用这些控件。

## 环境要求

- PySide6 **6.8.3** 与 Shiboken6（可通过 pip 安装）
- Qt **6.8.1** MSVC 2022（绑定针对该 Qt 版本构建）

## 构建

```bash
cmake -DBUILD_PYTHON_BINDINGS=ON -DCMAKE_PREFIX_PATH=C:/Qt/6.8.1/msvc2022_64 -G"Visual Studio 17 2022" -A x64 ..
cmake --build . --config Release --target FluentUI
```

模块产出路径：

```
build/bindings/PySide6/Release/FluentUI.pyd
```

## 已导出类型

目前导出：

- `FluWidget`
- `FluPushButton`
- `FluIconButton`

## 测试

```bash
python bindings/PySide6/test_bindings.py
```

> **注意**：当控件 API 发生变化（例如新增 `FluToggleButton::toggledChanged` 信号）时，需要重新生成 Shiboken 类型系统，新 API 才会出现在 Python 模块中。这是手动重新生成步骤，不会由构建自动完成。