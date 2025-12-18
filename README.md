LocalConverter Pro - 纯前端文档转换工具

LocalConverter Pro 是一个完全运行在浏览器端的 PDF、Word 和 Excel 格式互转工具。

它采用了 WebAssembly (Wasm) 和现代浏览器 API 技术，实现了零后端（No Backend）的数据处理。这意味着您的文件永远不会上传到服务器，所有转换都在您的设备本地完成，最大限度地保护了您的隐私。

✨ 功能特性

🛡️ 隐私优先：所有数据均在本地浏览器处理，无服务器上传。

📄 Word 转 PDF：保留基本排版，支持 .docx 格式。

📊 Excel 转 PDF：自动适配 A4 纸张布局，支持 .xlsx 格式。

📝 PDF 转 Word：提取 PDF 文本并重组为 .doc 格式。

📈 PDF 转 Excel：智能识别表格数据并导出为 .csv 格式。

⚡ 极速体验：基于 Wasm 技术，解析速度快。

📱 响应式设计：完美适配桌面端和移动端。

🛠️ 技术栈

本项目是一个单文件 HTML 应用，无需构建工具，直接运行。核心依赖如下：

UI 框架: Tailwind CSS (CDN)

PDF 解析: PDF.js (Mozilla)

Word 解析: Mammoth.js

Excel 处理: SheetJS (xlsx)

PDF 生成: html2pdf.js

🚀 快速开始

方式一：直接运行

下载本项目中的 index.html 文件。

双击直接在浏览器（Chrome, Edge, Firefox, Safari）中打开。

方式二：部署到 GitHub Pages

由于本项目是纯静态页面，非常适合托管在 GitHub Pages 上。

Fork 本仓库。

在仓库的 Settings -> Pages 中，将 Branch 设置为 main。

保存后即可获得在线访问链接。

⚠️ 技术说明与边界

PDF 转 Word：主要侧重于文本提取。由于 PDF 是一种视觉格式而非结构化格式，复杂的排版可能无法 100% 还原。

内存限制：由于是在浏览器内存中处理，建议处理的文件大小不超过 50MB，页数不超过 100 页，以避免浏览器崩溃。

字体：转换生成的 PDF 使用浏览器内置字体，可能与原始文档的系统字体略有差异。

📄 许可证

本项目遵循 MIT 许可证。