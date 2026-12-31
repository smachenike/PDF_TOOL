# 第三方组件声明

**PDF 工具箱（PDF Toolbox）** 使用了若干开源及第三方组件。本文件汇总主要组件、用途及许可证信息，便于用户了解软件的构成。各组件的著作权归其各自作者或权利人所有。

> 本软件不使用 AGPL 组件（不使用 PyMuPDF / MuPDF、iText、Ghostscript）。部分组件版本与完整许可证文本随安装包放在安装目录的组件元数据及许可证文件中；如有不一致，以对应组件随附的许可证文本为准。

## 主要组件清单

| 组件 | 用途 | 许可证 |
|---|---|---|
| PySide6 / Qt for Python（Qt 6） | 桌面端图形界面框架 | LGPL-3.0（动态链接分发） |
| PDFium（pypdfium2） | PDF 页面渲染、文本提取 | Apache-2.0 / BSD-3-Clause |
| qpdf（pikepdf） | PDF 结构操作、加密、元数据 | MPL-2.0 |
| pypdf | PDF 读写辅助 | BSD-3-Clause |
| reportlab | 生成水印、页码、签名等叠加层 | BSD-3-Clause |
| Pillow | 图像处理 | MIT-CMU |
| RapidOCR（rapidocr-onnxruntime） | 本地 OCR 识别 | Apache-2.0 |
| ONNX Runtime | OCR 推理引擎 | MIT |
| OpenCV（opencv-python-headless） | OCR 图像预处理 | Apache-2.0 |
| NumPy | 数值计算 | BSD-3-Clause |
| python-docx | 生成 Word 文档 | MIT |
| openpyxl | Excel 文档读写 | MIT |
| python-pptx | PowerPoint 文档生成 | MIT |
| pdfplumber | PDF 表格与文字抽取 | MIT |
| pdfminer.six | PDF 文本解析（pdfplumber 依赖） | MIT |
| cryptography | 加密与证书处理辅助 | Apache-2.0 OR BSD-3-Clause |
| cffi | cryptography 依赖 | MIT |
| pycryptodome | 数据加解密与验签辅助 | BSD-2-Clause / Public Domain |
| pywin32 | 调用本机 Microsoft Office COM 导出 PDF（仅 Windows，可选） | PSF License |
| LibreOffice（外部程序，不随本软件分发） | Office 转 PDF 的备用转换引擎 | MPL-2.0 |
| PyInstaller（构建期工具） | 打包 Windows 免安装目录 | GPL-2.0 with bootloader exception |
| Inno Setup（构建期工具） | 生成 Windows 安装包 | Inno Setup License |

## 关于 PySide6 / Qt（LGPL-3.0）

本软件以动态链接方式使用 PySide6 与 Qt 库，相关动态库以独立文件形式随程序目录分发。根据 LGPL-3.0：

- 您有权获取 PySide6 与 Qt 的源代码，可从上游项目获取：  
  - PySide6：https://code.qt.io/cgit/pyside/pyside-setup.git/  
  - Qt：https://code.qt.io/cgit/qt/  
- 您可以在不修改本软件其他部分的情况下，替换安装目录中对应的 LGPL 动态库文件（需确保 ABI 兼容）。
- LGPL-3.0 许可证文本可从 https://www.gnu.org/licenses/lgpl-3.0.html 获取，安装包的对应组件目录中也随附许可证文本。

## 关于外部程序

- **Microsoft Office**：Office 转 PDF 功能可选调用您本机已安装的 Microsoft Office（通过 COM）。Microsoft Office 由您自行取得并安装，不随本软件分发，其使用受您与 Microsoft 之间的许可协议约束。
- **LibreOffice**：Office 转 PDF 功能可选调用您自行安装的 LibreOffice 命令行程序。LibreOffice 不随本软件分发，其使用受其自身许可证约束。

未安装上述任一程序时，Office 转 PDF 功能会给出提示，不影响其他功能。

## 关于构建期工具

PyInstaller 与 Inno Setup 仅在构建发布包时使用，其许可证不改变本软件自身代码的许可状态。PyInstaller 的 bootloader exception 允许将打包后的可执行程序按本软件自身的许可条款分发。

## 其他说明

- PDF 转 Excel 使用 pdfplumber 及其依赖 pdfminer.six。
- 文档比对为项目内自研原生实现，使用 PDFium 渲染与文本能力及 Pillow 图像处理，不内置外部命令行比对程序，不使用 QtWebEngine，也不包含 iText / AGPL 组件。
- OCR 使用随软件安装的本地 RapidOCR 与 ONNX Runtime 模型，不上传文档。
- 若本清单与安装包内随附的许可证文件存在差异，以对应组件随附的许可证文本为准。

如您认为本软件的使用或声明侵犯了您的合法权益，请通过本仓库 Issues 联系我们处理。

Copyright © 2026 ZJX. All rights reserved.（本声明仅针对 PDF 工具箱自身内容；第三方组件权利归各自权利人所有。）
