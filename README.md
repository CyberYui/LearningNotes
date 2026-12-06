# LearningNotes · 学习笔记库

个人技术学习笔记，按主题分目录整理。**45 篇 Markdown**，覆盖三条主线：

- **前端**：HTML / CSS / JavaScript / Three.js
- **后端与部署**：Linux / MySQL / Redis / Tomcat / Nginx / Docker / Maven
- **数据与 AI**：Python 数据分析、Stable Diffusion

笔记以中文为主，代码、命令与专有名词保留英文。内容仍在持续补充。

> 想找某一块？先看下面的[主题索引](#主题索引)，再按[快速上路](#快速上路)的顺序读。

---

## 快速上路

| 你的目标 | 推荐路径 |
| --- | --- |
| 从零学网页开发 | `HtmlLearning/` → `CSSLearning/` → `JavaScriptLearning/` |
| 做 3D / 可视化页面 | `ThreeJSLearning/`（内含可直接打开的 Demo） |
| 搭一套后端运行环境 | `LinuxLearning/` → `MySQL_Learning/` / `RedisLearning/` → `Deploy/` |
| Java 方向 | `JavaLearning/`（Maven） |
| 数据分析 / Python | `Kaikeba/Python_dataAnaly/` |
| AI 绘图 | `AIdrawing/`（Stable Diffusion 上手 + 提示词速查表） |
| 考研英语 | `Examination/English/` |

---

## 主题索引

### 前端

| 主题 | 内容 | 入口 |
| --- | --- | --- |
| **HtmlLearning**<br>9 篇 + 6 个示例 | HTML 标签体系：基础、文本、列表、表格、表单、语义化、链接与媒体、其他。每个标签都配了一个可直接在浏览器打开的 `.html` 示例 | [HtmlLearning/HtmlLearning.md](HtmlLearning/HtmlLearning.md) |
| **CSSLearning**<br>8 篇 + 4 个示例 | 选择器、盒模型、视觉表现、布局（Flex / Grid）、响应式、动画与交互、工程化，附 4 个布局与动画示例页 | [CSSLearning/css-learning.md](CSSLearning/css-learning.md) |
| **JavaScriptLearning**<br>9 篇 | 基础语法、运算符与判断、循环、函数、数组、零碎知识点、关键字与保留字，另附一篇 HTML 简要笔记 | [JavaScriptLearning/JavaScript_Full.md](JavaScriptLearning/JavaScript_Full.md) |
| **ThreeJSLearning**<br>1 篇 + Demo | Three.js 入门笔记，附带 `Demo/` 可运行示例（three.js 已本地打包，离线可开） | [ThreeJSLearning/ThreeJSLearning.md](ThreeJSLearning/ThreeJSLearning.md) |

### 后端与部署

| 主题 | 内容 | 入口 |
| --- | --- | --- |
| **LinuxLearning**<br>2 篇 | 从零开始 Linux、CentOS 7 安装与初始配置 | [LinuxLearning/LinuxLearning.md](LinuxLearning/LinuxLearning.md) |
| **MySQL_Learning**<br>2 篇 | MySQL 安装：Windows（msi 与 zip 两种方式）、Linux（tar.gz，含阿里云源） | [MySQL_Learning/MySQL_Install.md](MySQL_Learning/MySQL_Install.md) |
| **RedisLearning**<br>3 篇 | Linux 安装 Redis、String 类型、Hash 类型 | [RedisLearning/RedisLinuxInstall.md](RedisLearning/RedisLinuxInstall.md) |
| **Deploy**<br>6 篇 | Tomcat / Nginx 解压版安装、通过域名直接访问站点、Docker 基础与镜像推送，附 `docker-compose.yml` 示例 | [Deploy/TomcatLinuxInstall.md](Deploy/TomcatLinuxInstall.md) |
| **JavaLearning**<br>1 篇 | Maven 相关知识 | [JavaLearning/Maven.md](JavaLearning/Maven.md) |
| **VueLearning** | 计划中，尚未开始 | — |

### 数据与 AI

| 主题 | 内容 | 入口 |
| --- | --- | --- |
| **AIdrawing**<br>2 篇 | Stable Diffusion 在 Windows 上的安装与使用（需 NVIDIA 显卡）；另有一张提示词「念咒表」 | [AIdrawing/AIdrawingNote.md](AIdrawing/AIdrawingNote.md) |
| **Kaikeba**<br>课程资料 | Python 数据分析课程完整资料：15 个实战案例（爬取、Excel / Word 批处理、可视化）源码与录播、课件 PDF、Python 思维导图 | [Kaikeba/](Kaikeba) |

### 其他

| 主题 | 内容 | 入口 |
| --- | --- | --- |
| **WindowsLearning** | Windows 10 使用贴士 | [WindowsLearning/Win10 tips.md](WindowsLearning/Win10%20tips.md) |
| **Examination** | 考研英语资料：熟词偏意、从句、写作句型（PDF / DOCX / PPTX / 音频） | [Examination/English/](Examination/English) |

---

## 仓库地图

```
LearningNotes/
├─ README.md               ← 你在这里
├─ INDEX.md                ← 知识地图（Obsidian 双链中心节点）
├─ HtmlLearning/           标签笔记 + Learning/*.html 示例
├─ CSSLearning/            样式笔记 + Learning/*.html 示例
├─ JavaScriptLearning/     JS 笔记 + 图示
├─ ThreeJSLearning/        Three.js 笔记 + Demo/
├─ Deploy/                 Tomcat / Nginx / Docker 部署笔记
├─ LinuxLearning/          Linux / CentOS7
├─ MySQL_Learning/         MySQL 安装笔记 + 截图
├─ RedisLearning/          Redis 笔记
├─ JavaLearning/           Maven
├─ VueLearning/            占位
├─ AIdrawing/              Stable Diffusion 笔记 + 截图 + 提示词表
├─ Kaikeba/                Python 数据分析课程资料
├─ Examination/English/    考研英语资料
└─ WindowsLearning/        Win10 贴士
```

> **给 clone 的朋友**：仓库里包含课程录播与图片素材，体积较大。只想读笔记的话，建议加 `--depth 1`，或按需 sparse-checkout 单个目录。

---

## 许可

笔记内容采用 [CC BY-NC 4.0](LICENSE)（署名-非商业性使用）。

---

## 说明

- 笔记记录的是**学习过程**，不是权威文档；如发现错误，欢迎提 Issue 或直接告诉我。
- 部分笔记写成时间较早（2022–2023），软件版本与当前最新版本可能有差异，命令请以官方文档为准。
