# pstack 中文交互式速查指南 (pstack-cheatsheet-zh)

> **非官方声明**：本项目为第三方中文交互式速查指南（非官方页面），与 Cursor 官方及原作者无隶属关系。页面中的剧本步骤、技能边界与工程原则均校验自上游开源仓库 [`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)，权威规则请以上游源码为准。

零构建依赖的单页中文交互式速查手册（`index.html`），面向在 **Cursor** 与 **Claude Code** 中使用 `pstack` 的工程师，方便按场景快速检索内置剧本、独立 Skill、模型预算规则与运行纠偏指令。

## 核心内容

1. **全局运行环境一键切换**：支持在 `Cursor` 原生指令（如 `/poteto-mode`）与 `Claude Code` 适配器语法（如 `/pstack:poteto-mode`）之间全局同步切换并一键复制提示词。
2. **`/poteto-mode` 机制图解与 22 个内置剧本试算**：四阶段渐进式运行架构图解，支持输入中英文自然意图匹配对应的内置剧本、标准 Todo 步骤、交付契约与上游 `playbooks/*.md` 源码链接。
3. **36 个独立 Skill 速查工作台**：按六大研发场景与触发机制（自然语言自动加载 / 仅显式输入直调 / 剧本路由或直调）分类检索，支持按 `/` 键快速聚焦搜索框并直达上游 `SKILL.md`。
4. **双端适配器对照与 `/setup-pstack` 预算模拟器**：对照 `Cursor` 与 `Claude Code` 运行时差异，实时预览并复制 `large / medium / small` 三档 9 角色模型配置规则。
5. **24 条内联工程原则与一句话纠偏**：分组浏览 24 条核心原则的触发时机、一行点名纠偏提示词及各自上游 `principle-*/SKILL.md` 源码外链。
6. **`/poteto-help` 易混辨析与提示词组装器**：涵盖六组高频易混技能对比、「目标 + 验收条件 + 关键约束」交互组装器及常见跑偏急救速查表。

## 打开方式

本仓库仅包含纯静态单文件页面 `index.html`，无需安装任何依赖或构建工具：

1. **本地直接打开**：克隆或下载本仓库后，使用任意现代浏览器直接打开 `index.html` 即可交互使用（离线环境下自动回退至系统无衬线与等宽字体）。
2. **本地静态服务预览（可选）**：
   ```bash
   python3 -m http.server 8080
   ```
   随后在浏览器访问 `http://127.0.0.1:8080/`。

## 致谢与上游链接

- **原作者**：Lauren Tan (`poteto`) · [GitHub `@poteto`](https://github.com/poteto) · [X `@poteto`](https://x.com/poteto)
- **上游官方仓库**：[`cursor/plugins/pstack`](https://github.com/cursor/plugins/tree/main/pstack)
- **上游设计自述**：[`pstack/README.md`](https://github.com/cursor/plugins/blob/main/pstack/README.md)
- **上游开源协议**：[`pstack/LICENSE`](https://github.com/cursor/plugins/blob/main/pstack/LICENSE) (`MIT License`, `Copyright (c) 2026 Lauren Tan`)

## 开源协议 (License)

本仓库采用 [MIT License](./LICENSE) 开源发布，完整保留上游 `Copyright (c) 2026 Lauren Tan` 版权声明。
