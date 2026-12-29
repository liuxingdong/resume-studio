# 简历大师 Pro（Resume Studio）

一款面向桌面端的**可视化简历设计与排版工具**，支持自由拖拽画布编辑、内容与版式分离、多模板主题切换、矢量 PDF / 高清图片导出以及可选的 AI 文本润色。

> 本仓库用于发布 **简历大师 Pro** 桌面端安装包与版本更新（Releases）。

![简历大师 Pro 可视化设计工作台](./docs/images/hero-editor.jpg)

---

## 界面预览

### 1. 多套模板与主题配色
内置商务精英、极简主义、时间轴专业、珊瑚卡片等模板，支持自定义主题色一键切换。

![模板与主题画廊](./docs/images/templates-themes.jpg)

### 2. 移动端预览与多格式导出
同步预览手机端效果，支持矢量 PDF、高清 PNG / JPG 导出与压缩质量控制。

![移动端预览与多格式导出](./docs/images/export-mobile.jpg)

---

## 下载与安装

### 最新版本（推荐）

- **Releases 下载页**：[https://github.com/liuxingdong/resume-studio/releases](https://github.com/liuxingdong/resume-studio/releases)
- **直达最新版**：[https://github.com/liuxingdong/resume-studio/releases/latest](https://github.com/liuxingdong/resume-studio/releases/latest)

### 支持平台

| 平台 | 安装包 | 系统要求 |
| :--- | :--- | :--- |
| Windows (x64) | `简历大师 Pro-Setup-<version>.exe` | Windows 10 / 11 (64 位) |

### 安装说明

1. 打开上方 **Releases** 页面，下载最新版本对应的 `.exe` 安装包（例如 `简历大师 Pro-Setup-0.1.0.exe`）。
2. 双击安装包，按向导选择安装目录并完成安装。
3. **SmartScreen 提示说明**：由于个人免费版安装包暂未购买商业代码签名证书，Windows 首次运行时可能会提示「Windows 已保护你的电脑」，确认安装包来源为本仓库 Releases 后，点击 **「更多信息」→「仍要运行」** 即可。

---

## 核心功能

- **可视化画布设计**：基于 Fabric.js，支持元素自由拖拽、缩放、吸附对齐、参考线、多页管理、撤销 / 重做（`Ctrl+Z` / `Ctrl+Y`）。
- **内容与版式分离**：在「内容」表单中填写个人信息、经历、技能等数据，画布自动同步渲染；支持随时切换模板而不丢失简历内容。
- **内置模板与主题**：提供商务精英、极简主义、时间轴专业、珊瑚卡片等多套内置模板与主题配色，支持自定义主题与 `.json` 模板导入 / 导出。
- **内置素材库**：自带职业矢量图标、插图、背景与装饰素材，支持导入与管理本地图片（PNG / JPG / GIF / WebP / SVG）。
- **多端预览与导出**：支持桌面预览、移动端预览，以及矢量 **PDF**、高清 **PNG / JPG** 导出和系统打印，可配置分辨率、压缩质量与页面范围。
- **可选 AI 润色**：支持接入 OpenAI / DeepSeek / 通义千问等兼容 HTTPS 接口（需用户自行配置 API Key）；支持「上传前匿名化脱敏」与「本地处理优先」开关。
- **自动更新**：内置版本更新检测，安装后会在启动时静默检查 GitHub Releases 新版本，也可以随时点击界面**右下角橙色向上箭头按钮**或设置中心「检查更新」手动检测。

---

## 数据存储与隐私说明

- **本地优先**：你的所有简历、自定义模板与导入素材均默认保存在本地电脑（SQLite 数据库及应用数据目录），开发者不设云端服务器收集或上传你的简历内容。
- **密钥保护**：若你配置了 AI API Key，桌面端会优先通过操作系统级安全存储（Windows DPAPI）加密保存，界面仅显示脱敏提示。
- **第三方 AI 接口**：仅在你主动触发 AI 润色且关闭「本地处理优先」时，才会向你自己填写的 HTTPS 接口地址发送待润色文本；请确保所选 AI 服务商符合你的隐私要求。

---

## 版本更新机制

1. 每次发布新版本时，本仓库 Releases 会同时提供安装包（`.exe`）、差分更新包（`.blockmap`）和版本清单（`latest.yml`）。
2. 已安装客户端检测到新版本后，会**弹窗询问是否立即升级**，不会在未经允许的情况下偷偷下载。
3. 确认下载后，下载完成会再次提示 **「重启并安装」**，升级过程保留你本地的简历与设置数据。

---

## 常见问题

**Q：软件检查更新提示失败或下载很慢？**
A：自动更新源托管在 GitHub Releases，受部分地区网络环境影响可能出现连接超时或速度较慢。你也可以随时打开浏览器访问 [Releases 页面](https://github.com/liuxingdong/resume-studio/releases) 手动下载最新安装包覆盖安装（本地数据会保留）。

**Q：如何备份我的设置或自定义模板？**
A：进入软件「设置中心」→「模板管理」/「数据管理」，可将自定义模板与偏好设置导出为 `.json` 文件（备份文件不包含 API Key）。

---

## 开源组件致谢

本项目基于以下开源项目构建，感谢所有开源社区贡献者（各组件遵循其各自开源协议）：

- [Electron](https://www.electronjs.org/)
- [Vue 3](https://vuejs.org/) / [Pinia](https://pinia.vuejs.org/) / [Vue Router](https://router.vuejs.org/)
- [Element Plus](https://element-plus.org/)
- [Fabric.js](http://fabricjs.com/)
- [better-sqlite3](https://github.com/WiseLibs/better-sqlite3)
- [electron-builder](https://www.electron.build/) / [electron-updater](https://www.electron.build/auto-update)

---

## 开源协议（License）

本项目采用 **[MIT License](./LICENSE)** 协议开源。你可以在遵循协议条款、保留原版权声明与许可声明的前提下自由使用、复制、修改和分发本软件。

---

## 免责声明（Disclaimer）

1. **按「原样」提供**：本软件按「原样」（"AS IS"）提供，不附带任何明示或暗示的担保，包括但不限于适销性、特定用途适用性和不侵权的担保。在任何情况下，作者或版权持有人均不对因使用或无法使用本软件而导致的任何直接、间接、偶然、特殊或后果性损害（包括但不限于数据丢失、求职结果、业务中断等）承担责任。
2. **数据备份责任**：尽管软件将数据保存在本地并提供了备份功能，但操作系统异常、磁盘损坏、误删等情况仍可能导致数据丢失。请用户自行定期备份重要简历文件与导出副本。
3. **第三方服务与费用**：本软件内置的 AI 润色功能仅作为客户端调用入口，不内置、不代理任何付费 API。使用第三方 AI 服务所产生的费用、合规责任及数据处理风险均由用户与对应服务商自行承担。
4. **内容合法性**：用户使用本软件编辑、生成、导出的简历内容及导入的图片/素材应确保合法合规，不得侵犯他人知识产权、肖像权或隐私权；相关法律责任由用户自行承担。
5. **下载渠道安全**：请仅从本官方仓库的 [GitHub Releases](https://github.com/liuxingdong/resume-studio/releases) 页面下载安装包。从第三方非官方渠道获取的修改版或重打包文件，作者不对其安全性、完整性负责。
6. **无官方关联**：文中提及的 OpenAI、DeepSeek、通义千问、GitHub 等名称与商标均归其各自权利人所有，与本项目无隶属或官方背书关系。
