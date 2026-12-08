# Hi, I'm Wakem (`@Wakme`)

**AI Agent & Full-Stack Engineer · AI Agent / AI 应用全栈工程师**

Building **AI Agent harnesses, MCP/ACP toolchains, stateful agent workflows**, and clean, zero-friction developer & AI interfaces.  
专注 **AI Agent 工程化、MCP/ACP 工具链协议、长任务工作流运行时** 与高质感前后端交互体验。

---

## Featured Projects · 精选代表作

| Project | Focus & Engineering Highlights · 项目定位与工程亮点 | Stack |
| :--- | :--- | :--- |
| **[t3-link](https://github.com/Wakme/t3-link)** | Bridge & MCP/ACP runtime connecting external AI apps (**Gemini Mac App** via macOS Accessibility & **Gemini Web** via Chrome MV3 extension + local HTTP relay) into T3 Code with explicit tool-call authorization.<br/>将外部 AI 客户端通过 macOS 辅助功能 / MV3 扩展 + 本地回环中继桥接至 T3 Code，内置授权审批、文件/命令 MCP 服务与容器化隔离。 | `Node.js` `MCP/ACP` `Chrome MV3` `macOS Native` `Express` `Zod` |
| **[Foreman](https://github.com/Wakme/Foreman)** | Stateful workflow runner & visual graph viewer for long-running Agent tasks — decouples execution state, branching/looping, and independent verifiers from agent conversation memory.<br/>面向长链 Agent 任务的外置状态工作流引擎与可视化 Viewer，把步骤编排、分支重试与独立校验从对话记忆中彻底解耦。 | `TypeScript` `Node.js` `Codex CLI` `Workflow Engine` `Web Viewer` |
| **[omin](https://github.com/Wakme/omin)** | Local-first Codex work memory & self-evolving skill system — mines local agent sessions into daily evolution reports, candidate skills, and reusable Markdown skills.<br/>本地优先的 Agent 工作记忆与自进化 Skill 系统，从真实会话中提炼演进报告并沉淀可复用技能库。 | `TypeScript` `Claude Agent SDK` `SQLite (sql.js)` `Lark SDK` |
| **[designers-eye](https://github.com/Wakme/designers-eye)** | Zero-dependency interactive visual design workbench (*P·A·R·C* principles) with squint/blur mode, draggable alignment guides, red-pen coordinate annotations, and an AI grading feedback loop.<br/>零第三方依赖的设计训练与 AI 评分闭环工作台，内置眯眼模式、参考线、红笔坐标标注与五维能力雷达图。 | `Node.js` `Vanilla JS (ESM)` `CSS` `AI Grading` |

---

## Open-Source Contributions · 开源贡献

Active contributor to production AI coding harnesses and developer tools:

- **[pingdotgg/t3code](https://github.com/pingdotgg/t3code)** —
  [PR #46246](https://github.com/pingdotgg/t3code/pull/46246) *(Merged)*: Fixed mobile Markdown table rendering for file links containing pipe characters;
  [PR #49642](https://github.com/pingdotgg/t3code/pull/49642) *(Open)*: Preserved mid-turn steer ordering around tool execution steps in Antigravity integration.
- **[amontlabs/lcu](https://github.com/amontlabs/lcu)** —
  [PR #104](https://github.com/amontlabs/lcu/pull/104) *(Merged)*: Cleaned up harness tool-description commentary guidance for Antigravity computer-use integration.
- **[ledondev520/hajimi_tok](https://github.com/ledondev520/hajimi_tok)** —
  [PR #1](https://github.com/ledondev520/hajimi_tok/pull/1), [PR #2](https://github.com/ledondev520/hajimi_tok/pull/2), [PR #4](https://github.com/ledondev520/hajimi_tok/pull/4) *(All Merged)*: Refactored Bento dashboard UI with a multi-theme system (incl. Tremor light/dark enterprise themes) and fixed `ResizeObserver` / SVG `viewBox` chart layout bugs.

---

## Architecture Notes · 工程思考与沉淀

- [长链任务里，别让 Agent 记状态](https://github.com/Wakme/Foreman/blob/main/%E9%95%BF%E9%93%BE%E4%BB%BB%E5%8A%A1%E9%87%8C%EF%BC%8C%E5%88%AB%E8%AE%A9%20Agent%20%E8%AE%B0%E7%8A%B6%E6%80%81.md) — Why workflow state, branching, and verification belong outside agent context windows (`Foreman`).
- [Self-Evolving Agent Research](https://github.com/Wakme/omin/blob/main/omni-next/docs/research-self-evolving.md) — Exploring session memory, skill extraction, and local-first evolution loops (`omin`).

---

## Tech Stack · 技术栈

- **AI & Agent Engineering**: MCP (`@modelcontextprotocol/sdk`), ACP, Claude Agent SDK, Codex / Antigravity Harness Integration, Stateful Agent Workflows, Computer Use
- **Full-Stack & Web**: TypeScript, JavaScript (ESM), Node.js, React, Express, Zod, Chrome Extensions (MV3), Modern CSS / Design Systems, SQLite
- **Systems & Earlier Background**: macOS Native Automation / Accessibility Bridge, Containerfile / Docker, Java (Spring), Python, Go

---

> Open to **AI Agent / AI Application Full-Stack Engineer** opportunities and interesting open-source collaborations.  
> 欢迎交流 **AI Agent 工程化、开发工具链** 及相关岗位机会，可通过 GitHub Issues / PR 联系我。
