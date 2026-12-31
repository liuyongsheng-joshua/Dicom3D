# Dicom3D

Dicom3D 的 NSIS 安装包工程。Dicom3D 是一款基于 VTK 9.3 + Qt 5.14.2 的 DICOM 医学影像查看器。

安装包已内置完整 Qt 运行库及全部依赖（平台插件、图像/图标/样式插件、软件 OpenGL、dcm2niix / elastix / pigz 辅助工具），安装到目标机器后**无需安装 Qt 即可独立运行**。

## 安装

下载并运行 `Dicom3D-Setup-1.0.0.exe`：

- 默认安装目录：`C:\Program Files\Dicom3D`
- 安装过程中可勾选是否创建桌面快捷方式
- 卸载：开始菜单 → Dicom3D → 卸载 Dicom3D，或运行安装目录下的 `Uninstall.exe`

## 目录结构

```
.
├── Dicom3D-Setup-1.0.0.exe   # 已编译好的安装包
├── setup.nsi                 # NSIS 安装脚本
├── mmico.ico                 # 应用图标
└── README.md
```

## 重新打包

### 前置条件

- [NSIS 3.x](https://nsis.sourceforge.io/)（含 MUI2 与简体中文语言包）
- Qt 5.14.2（msvc2017_64），使用 `windeployqt` 部署运行库
- 已编译好的 `Dicom3D.exe` 及其运行依赖（`vtktoken-9.3.dll`、`sys\win\` 下的辅助工具等）

### 步骤

1. 将待打包的应用放入 `app\` 目录（需包含 `Dicom3D.exe` 及全部运行依赖）；
2. 在 `app\` 目录下运行 Qt 的 `windeployqt`，补齐 Qt 运行库与插件：

   ```
   windeployqt --release --compiler-runtime --dir app app\Dicom3D.exe
   ```

3. 编译安装包：

   ```
   makensis setup.nsi
   ```

4. 生成的安装包为 `Dicom3D-Setup-1.0.0.exe`。

> 说明：`setup.nsi` 中的 `SRC_DIR` 指向 `app` 目录，打包前请确保该目录已就绪。
