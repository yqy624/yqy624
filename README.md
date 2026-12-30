<div align="center">

# Hi, I'm Yquiety (牙签鱼) 👋

**Zero-Bloat Developer Tooling · Pure-Rust Engineering Engines · Multi-Agent Systems**  
*我喜欢把复杂、笨重、烧 Token 或吃内存的工程痛点，做成「点开即玩、零外部依赖、毫秒级响应」的开源作品。*

[![Tech Blog](https://img.shields.io/badge/Tech_Blog-yqy666.online%2Fblog-0f766e?style=flat-square&logo=rss&logoColor=white)](https://yqy666.online/blog/)
[![RollUI Live](https://img.shields.io/badge/Live_Studio-RollUI_v1.0-ea580c?style=flat-square&logo=html5&logoColor=white)](https://yqy624.github.io/RollUI/)
[![OpenZebra Live](https://img.shields.io/badge/Live_Workbench-OpenZebra_v2.3-2563eb?style=flat-square&logo=rust&logoColor=white)](https://yqy624.github.io/open-zebra/)
[![npm rollui-cli](https://img.shields.io/npm/v/rollui-cli?style=flat-square&logo=npm&label=npx%20rollui-cli&color=cb3837)](https://www.npmjs.com/package/rollui-cli)

</div>

---

## 🏛️ Flagship Open-Source Showroom · 代表作深度展厅

> 💡 **无需安装环境** —— 下面两款核心引擎均已编译为**纯浏览器离线单文件工作台**，点下方 `Live` 链接 1 秒直接上手试玩。

---

### 1. 🎲 [RollUI v1.0](https://github.com/yqy624/RollUI) — *Single-File Offline Frontend Project Remixer (`0 LLM Tokens`)*

> **把整个 React (`.tsx`/`.jsx`)、Vue 3 (`.vue`) 或 HTML 前端项目文件夹拖进浏览器 → 按 `空格键` 在 `2×2 四宫格` 里同时抽 4 套排版与配色方案 → 锁定满意的区块微调字体/圆角/间距 → 一键导出干净源码与 `DESIGN.md` 设计规范。**

- 🌐 **免安装在线试玩**：**[GitHub Pages 主站](https://yqy624.github.io/RollUI/)** · **[国内极速镜像（免梯秒开）](https://yqy666.online/rollui/)**
- 💻 **本地零依赖命令行**：`npx rollui-cli ./your-frontend-folder`
- 📦 **开源仓库（MIT）**：**[github.com/yqy624/RollUI](https://github.com/yqy624/RollUI)**（如果帮你的前端原型省了 Token，欢迎点颗 ⭐ Star！）

<p align="center">
  <a href="https://github.com/yqy624/RollUI">
    <img src="https://raw.githubusercontent.com/yqy624/RollUI/main/demo.gif" width="100%" alt="RollUI v1.0 Live Demo" />
  </a>
</p>

| 2×2 四宫格同屏对比抽卡 (`4-Up Moodboard`) | 五格式工程闭环导出 (`TSX / Vue / DESIGN.md / PNG`) |
| :---: | :---: |
| <a href="https://github.com/yqy624/RollUI"><img src="https://raw.githubusercontent.com/yqy624/yqy624/main/assets/rollui-quad.png" width="100%" alt="RollUI 2x2 Quad Moodboard" /></a> | <a href="https://github.com/yqy624/RollUI"><img src="https://raw.githubusercontent.com/yqy624/yqy624/main/assets/rollui-export.png" width="100%" alt="RollUI 5-Format Export" /></a> |

<details>
<summary><b>🔍 点击展开底层工程细节：没有大模型、不执行 <code>eval()</code>，它是怎么给整份 React/Vue 项目换装还不崩排版的？</b></summary>
<br>

1. **零执行静态多文件缝合引擎（Zero-`eval` Project Folder Stitcher）**：在浏览器内存中静态解析整个前端目录，自动跳过 `main.tsx` / `App.tsx` 路由空壳定位真实业务视图，内联本地 CSS、静态提取 `tailwind.config` 自定义色板、还原本地 SVG 与 100+ `lucide-react` 矢量图标，展开 `.map()` / `v-for` 列表卡片——**全程不执行导入项目的任何一行 JS 脚本**。
2. **Declarative Shadow DOM 样式隔离移植**：单 HTML 内置 **4,624 份 MIT 开源 UI 组件** 与 **36 套 WCAG AA 对比度校验色板（8 大风格流派：极夜暗黑、新粗野主义、暖调社论、柔和现代等）**，用 `<template shadowrootmode="open">` 封装移植，绝不污染宿主页面选择器。
3. **实时包围盒几何体检防崩（Live Bounding-Box Geometry Guard）**：每次宏观布局重组（双栏左右镜像、分屏撞色、居中堆叠、Bento 卡片网格）后，实时在 `1280px` 与 `390px` 测量 DOM 包围盒——一旦检测到横向溢出、兄弟区块重叠、文字异常挤压或表单字段乱序，毫秒级无损回滚降级（已通过 **1,120+ 次连续随机压力回归测试**）。
4. **AI 协同设计交接闭环**：支持直出打平后的 **React TSX**、**Vue 3 SFC**、**独立 HTML**、**CSS / Tailwind Tokens**、**1600×1000 分享海报** 以及可直接喂给 Cursor / Claude Code / Antigravity 的 **`DESIGN.md` + `SKILL.md`**。

👉 **[进入仓库阅读完整源码与设计规范 →](https://github.com/yqy624/RollUI)**
</details>

---

### 2. 🦓 [OpenZebra v2.3](https://github.com/yqy624/open-zebra) — *100% Pure-Rust Construction Schedule, Network Diagram & AutoCAD `.dxf` Engine*

> **零 Java 虚拟机、零 Office 依赖 —— 用纯 Rust 原生逆向直读 MS Project (`.mpp` 二进制复合文档)、Oracle Primavera P6 (`.xer` 自动识别 GB18030/UTF-8) 与 Excel 公式工期表，约 `45 ms` 生成符合国标 `JGJ/T 121` 的红黑双代号时标网络图、审定版横道图、A0–A4 矢量 PDF 与分层 AutoCAD `.dxf` 施工图纸，内置标准 MCP Server。**

- 🌐 **免安装在线工作台**：**[GitHub Pages 交互版](https://yqy624.github.io/open-zebra/)** · **[国内完整演示工作台](https://yqy666.online/open-zebra-v2/)**
- 📦 **开源仓库 & 跨平台单文件二进制**：**[github.com/yqy624/open-zebra](https://github.com/yqy624/open-zebra)**

| 交互式施工进度与网络图工作台 | 原生直出国标双代号时标网络图 & AutoCAD `.dxf` |
| :---: | :---: |
| <a href="https://github.com/yqy624/open-zebra"><img src="https://raw.githubusercontent.com/yqy624/open-zebra/main/docs/showcase_workbench.png" width="100%" alt="OpenZebra Workbench" /></a> | <a href="https://github.com/yqy624/open-zebra"><img src="https://raw.githubusercontent.com/yqy624/open-zebra/main/docs/showcase_cad_dxf.png" width="100%" alt="OpenZebra AutoCAD DXF" /></a> |

<details>
<summary><b>🔍 点击展开底层工程细节：为什么市面上几乎没有开源的国标双代号时标网络图 + 纯 Rust <code>.mpp</code> 解析器？</b></summary>
<br>

1. **纯 Rust 零外部运行时直读三大工程格式**：脱离笨重的 Java MPXJ，直接解析 MS Project `.mpp`（OLE2 Compound File 二进制属性流）、水利水电/大型基建标配的 Oracle Primavera P6 `.xer`（原生兼容国内旧版 `GB18030` 与 `UTF-8` 编码）以及带公式的 Excel `.xlsx` 计划表。
2. **国标 `JGJ/T 121` 双代号时标网络图拓扑与布线算法**：完整实现 CPM 关键路径法（`FS / SS / FF / SF` 搭接关系）、虚工作自动消冗引入、波形线自由时差绘制、红线关键线路高亮、WBS 分区泳道、前锋线纠偏与按合同完工红线一键倒排压缩。
3. **CAD 级多格式工业交付**：原生输出带独立图层（关键线层、波形线层、时标刻度层、节点编号层）的 **AutoCAD `.dxf`**、**A0~A4 矢量 PDF**、同轴劳动力动态分布曲线及施工方案《表 3.1-1》结构化数据总线，同时内置 **Model Context Protocol (MCP)** 供 AI Agent 一句话排工期出图。

👉 **[进入仓库查看架构解析与实测样图 →](https://github.com/yqy624/open-zebra)**
</details>

---

### 3. 🤖 [EduAgent Digital Workforce](https://github.com/yqy624/eduagent-digital-workforce) — *Multi-Agent Collaborative Education Platform*

> **面向真实教学场景的五角色多智能体（Multi-Agent）数字员工协同平台 —— 融合本体层 + 记忆层架构、RAG 检索增强与 YOLOv11 课堂视觉感知，提供教师 / 学生 / 管理员三端开箱可演示工作台。**

- 📦 **开源仓库**：**[github.com/yqy624/eduagent-digital-workforce](https://github.com/yqy624/eduagent-digital-workforce)**

| 数字员工代号 | 职责分工 | 核心技术栈 |
| :--- | :--- | :--- |
| **知问（Q&A Agent）** | 课程知识库精准答疑、溯源引用与启发式追问 | `FastAPI` · `LangChain` · `Ontology + Memory RAG` |
| **笔正（Grading Agent）** | 作业与主观题多维批改、错因归类与订正建议 | `Structured Output` · `Rubric Evaluation` |
| **明察（Vision Agent）** | 课堂学习行为与专注度视觉识别分析 | `Ultralytics YOLOv11` · `Computer Vision` |
| **知微（Analytics Agent）** | 班级/个体学情画像、薄弱知识点追踪与学习计划生成 | `Data Aggregation` · `Vue 3 Dashboard` |
| **守则（Guardrail Agent）** | 教学合规督导、防直接代写答案拦截与安全护栏 | `Policy Guardrails` · `Multi-Agent Routing` |

---

## 🧰 Engineering Stack & Links · 技术栈与传送门

| 领域 | 常用工具与技术栈 |
| :--- | :--- |
| **系统与高性能引擎** | `Rust` · Binary Format Parsing (`OLE2 / .mpp / .xer / .dxf / SVG / PDF`) · `CLI` |
| **前端与离线架构** | `TypeScript` · `Vanilla ES Modules` · `Declarative Shadow DOM` · `React` · `Vue 3` · `Tailwind CSS` · `Playwright` |
| **AI Agent 与后端** | `Python` · `FastAPI` · `LangChain / LangGraph` · `MCP (Model Context Protocol)` · `RAG` · `YOLOv11` |
| **基础设施** | `Linux (Arch / Ubuntu)` · `Docker` · `Nginx / Caddy` · `Systemd` · `GitHub Actions` |

- 📝 **个人技术博客（国内极速）**：[https://yqy666.online/blog/](https://yqy666.online/blog/)
- 🌍 **海外分站与在线实验场**：[https://yquiety.go.altare.global/](https://yquiety.go.altare.global/)
- 💬 **问题反馈 / 架构交流**：欢迎在 [RollUI Discussions](https://github.com/yqy624/RollUI/discussions) 或各仓库 Issue 区直接交流！
