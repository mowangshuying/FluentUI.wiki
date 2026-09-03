# 快速开始

> **语言：** [English](Guide-01-Getting-Started) | 简体中文

本指南介绍如何构建并运行 FluentUI。

## 环境要求

- Qt **6.9.0**（MSVC 2022 64 位），安装于 `C:/Qt`（本机另有 5.15.2 / 6.5.1 / 6.8.1）
- CMake **>= 3.20**
- C++17
- Visual Studio 17 2022
- Qt 模块：`Core`、`Widgets`、`Svg`、`Charts`、`Core5Compat`

## 构建

```bash
# 使用 Visual Studio 17 2022 生成器配置
mkdir build && cd build
cmake -DCMAKE_PREFIX_PATH=C:/Qt/6.9.0/msvc2022_64 -G"Visual Studio 17 2022" -A x64 ..

# 编译（默认 Debug 配置）
cmake --build . --config Debug
```

> 编译产物输出至 `build/debug/bin/`（包含 `Gallery.exe`、`Examples.exe` 等）。

## 运行 Gallery

```powershell
# 先将 Qt 动态库目录加入 PATH
$env:PATH = "C:\Qt\6.9.0\msvc2022_64\bin;" + $env:PATH
& "build\debug\bin\Gallery.exe"
```

Gallery 涵盖全部 59 个控件展示页，并附带示例代码。

### CMake 预设

`CMakeUserPresets.json` 提供了 `6.8.1_msvc2022_64` 预设（Ninja x64，`QTDIR=C:/Qt/6.8.1/msvc2022_64`），适合不重配 VS 生成器时使用。

### CMake 选项

| 选项 | 默认值 | 说明 |
|------|--------|------|
| `USE_QRC` | `TRUE` | 使用 Qt 资源文件（`.qrc`） |
| `BUILD_GALLERY` | `TRUE` | 构建 Gallery 演示应用 |
| `BUILD_ICONTOOL` | `FALSE` | 构建图标工具 |
| `BUILD_PYTHON_BINDINGS` | `FALSE` | 构建 PySide6 Python 绑定 |

## 辅助脚本

`scripts/` 目录提供构建/打包/清理脚本：

- `build&pack.bat` — vcvarsall + Ninja + Qt 6.9.0 Release 构建并打包全部
- `clean.bat` — 删除 `build/` 目录
- `format.bat` / `format.sh` — 对整个代码库执行 clang-format
- `lupdate.bat` / `lrelease.bat` — 刷新并发翻译文件
- `pushTag.bat` — 推送 git 标签到远端
- `dellogs.bat` — 清理日志文件
- `package.bat` — 组装可分发目录（运行时资源、QSS、代码示例、i18n，windeployqt 部署）

## Python 绑定（可选）

```bash
cmake -DBUILD_PYTHON_BINDINGS=ON -DCMAKE_PREFIX_PATH=C:/Qt/6.8.1/msvc2022_64 -G"Visual Studio 17 2022" -A x64 ..
cmake --build . --config Release --target FluentUI
```

模块产出：`build/bindings/PySide6/Release/FluentUI.pyd`；测试：`python bindings/PySide6/test_bindings.py`。详见 [CHN-06 Python 绑定](Guide-06-Python-Bindings-zh-CN)。