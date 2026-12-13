<h1 align="center">Hi, I'm Jingwen Fan (范敬文) 👋</h1>

<p align="center">
  <strong>AI 时代超级个体 · Compound AI-Native Builder</strong><br />
  <sub>From multimodal &amp; embodied AI to developer agents, infrastructure, and formal verification · 从多模态与具身智能走向 Agent 产品、工程工具链与形式化验证</sub>
</p>

<p align="center">
  <a href="#-flagship--priority-showcase--代表作与重点项目">Showcase / 重点项目</a> ·
  <a href="#-track-1--学习架构-architecture-learning">学习架构 / Architecture</a> ·
  <a href="#-track-2--工具试用-tool-trials">工具试用 / Tools</a> ·
  <a href="#-track-3--研究复现-research-reproducibility">研究复现 / Research</a> ·
  <a href="#-最新文章--latest-articles">文章 / Articles</a> ·
  <a href="#-联系方式--contact">联系 / Contact</a>
</p>

---

## 🧬 About / 经历

**中文**：从 0 到 1 构建 AI 产品，横跨多模态算法、具身智能、Agent 应用、工程交付与开源实践。

**English**: Building AI-native systems from 0 to 1 across multimodal models, embodied intelligence, coding agents, developer tools, and reproducible research.

> AI-native 时代，**复合型**是必然趋势。当 AI 能在任何单一领域做到足够深，真正的壁垒不再是「你有多精」，而是「你能跨多远」—— 跨领域的经验与认知，才是驱动 AI 的最大杠杆。
>
> *In the AI-native era, breadth paired with depth is the real moat — cross-domain intuition is the highest leverage you can give an AI.*

---

## ⭐ Flagship & Priority Showcase / 代表作与重点项目

### Flagship Work / 核心旗舰

| Project / 项目 | What it does / 简介 | Verified Entrypoint / 验证入口 |
| :--- | :--- | :--- |
| [**awesome-architecture**](https://github.com/study8677/awesome-architecture) | **AI 时代系统设计图谱与教程**：中英双语系统设计教程、真实系统架构图（含 Claude Code / Codex / RAG / Agents）与端到端案例。<br/>*The System Design Primer for the AI Era with bilingual tutorials, architecture maps, and end-to-end cases.* | [Live Interactive Reader](https://study8677.github.io/awesome-architecture/) |
| [**repobrain**](https://github.com/study8677/repobrain) ([`v0.4.0`](https://github.com/study8677/repobrain/releases/tag/v0.4.0)) | **跨 IDE 本地代码知识引擎**：单次查询追踪跨 Git 仓库的 HTTP / gRPC / 事件依赖，适配 Codex、Claude Code 与 MCP。<br/>*Cross-IDE local codebase knowledge engine tracing HTTP, gRPC &amp; event dependencies across repos.* | [`INSTALL.md`](https://github.com/study8677/repobrain/blob/main/INSTALL.md) · [`AI_INSTALL.md`](https://github.com/study8677/repobrain/blob/main/AI_INSTALL.md) |

### Priority Showcase / 重点展示项目（3 项）

- **[Readme.skill](https://github.com/study8677/Readme.skill)** ([`v2.6.0`](https://github.com/study8677/Readme.skill/releases/tag/v2.6.0) · [阮一峰周刊 #395](https://www.ruanyifeng.com/blog/2026/05/weekly-issue-395.html))
  - **CN/EN**: 100% 本地只读运行的 AI 编程档案与年度报告 Skill —— 把 Claude Code / Codex CLI 历史或月度计数转化为默认匿名的开发者画像与 1080×1920 竖屏 SVG 海报。*100% local &amp; read-only skill turning Claude Code / Codex history into anonymized developer profiles, annual recaps, and SVG posters.*
  - **Try offline demo / 离线预览年报** (`v2.6.0` / `main`):
    ```sh
    git clone https://github.com/study8677/Readme.skill.git && cd Readme.skill
    python3 skills/readme-skill/scripts/year_report.py --demo
    ```
  - **Install / 安装**: Claude Code `/plugin marketplace add study8677/Readme.skill` → `/plugin install readme-skill@study8677` (or [`v2.6.0` release archive](https://github.com/study8677/Readme.skill/releases/tag/v2.6.0))

- **[Agent_View_Controller-AVC](https://github.com/study8677/Agent_View_Controller-AVC)** ([`v0.5.0`](https://github.com/study8677/Agent_View_Controller-AVC/releases/tag/v0.5.0) · [Demo GIF](https://github.com/study8677/Agent_View_Controller-AVC/blob/main/docs/avc-demo.gif) · [阮一峰周刊 #397](https://www.ruanyifeng.com/blog/2026/05/weekly-issue-397.html))
  - **CN/EN**: 面向 CLI 编码 Agent 的原生交互审查视图层（`JSON in → 原生交互界面审查 → 修改后 JSON out`），让人类在 Agent 执行前确认、重排或跳过步骤。*The visual human-in-the-loop layer for CLI coding agents (`JSON in -> interactive native UI -> edited JSON out`).*
  - **Install macOS binary (`v0.5.0` via [`homebrew-tap`](https://github.com/study8677/homebrew-tap)) &amp; built-in demos**:
    ```sh
    brew install study8677/tap/avc
    avc demo              # Open interactive plan review (or: avc demo graph)
    ```
  - **Agent integrations / Agent 集成示例**: [`examples/claude-code-plan.sh`](https://github.com/study8677/Agent_View_Controller-AVC/blob/main/examples/claude-code-plan.sh) · [`examples/codex-review.sh`](https://github.com/study8677/Agent_View_Controller-AVC/blob/main/examples/codex-review.sh)

- **[llm-router](https://github.com/study8677/llm-router)** ([`v0.1.1`](https://github.com/study8677/llm-router/releases/tag/v0.1.1))
  - **CN/EN**: 自托管 OpenAI 兼容智能路由网关，提供 `auto` / `auto-coding` / `auto-longtext` 虚拟模型，支持 SSE 流式、工具调用、多模态透传、失败 fallback 与本地 `/admin` 控制台。*Self-hosted OpenAI-compatible AI Gateway with cost-aware `auto` / `auto-coding` / `auto-longtext` routing, SSE streaming, tool calling, multimodal passthrough &amp; `/admin` UI.*
  - **Try offline local demo &amp; checks (Node.js ≥ 20)**:
    ```sh
    git clone https://github.com/study8677/llm-router.git && cd llm-router
    npm ci && npm run demo -- --check   # Or interactive demo: npm run demo
    npm run check                        # Build + full test suite
    ```

---

## 🧭 Project Directory by Track / 三大方向入口

### 📚 Track 1 · 学习架构 (Architecture Learning)

| Project | Description (CN / EN) | Entrypoint / 入口 |
| :--- | :--- | :--- |
| [**awesome-architecture**](https://github.com/study8677/awesome-architecture) | AI 时代系统设计教程、真实架构图谱与端到端实战案例。<br/>*AI-era system design primer, real-system architecture maps &amp; cases.* | [Live Reader](https://study8677.github.io/awesome-architecture/) |
| [**architecture-copilot**](https://github.com/study8677/architecture-copilot) | 给 Claude Code / Cursor / Codex 用的「架构共创 + 真实仓库体检」Skill。<br/>*Architecture co-design &amp; evidence-based repo audit skill.* | `python3 examples/ai-gateway/main.py` |
| [**Lling0000/Vibe_coding_guide**](https://github.com/Lling0000/Vibe_coding_guide) | 中文优先的 Vibe Coding / AI 工程工作流指南（Specs / Worktrees / CI / Review）。<br/>*Chinese-first Vibe Coding engineering workflow guide.* | [Docs Site](https://lling0000.github.io/Vibe_coding_guide/) |
| [**easy-claude-code**](https://github.com/study8677/easy-claude-code) | 把 AI Agent 拆到只剩核心骨架的入门学习项目与练习路线。<br/>*Minimalist hands-on guide to building a working coding agent.* | [Repository](https://github.com/study8677/easy-claude-code) |

### 🔧 Track 2 · 工具试用 (Tool Trials)

| Project | Description (CN / EN) | Verified Try / Install |
| :--- | :--- | :--- |
| [**repobrain**](https://github.com/study8677/repobrain) | 本地跨仓代码知识与依赖追踪引擎（[`v0.4.0`](https://github.com/study8677/repobrain/releases/tag/v0.4.0)）。<br/>*Local cross-repo code context &amp; dependency engine.* | [`INSTALL.md`](https://github.com/study8677/repobrain/blob/main/INSTALL.md) |
| [**Readme.skill**](https://github.com/study8677/Readme.skill) | 本地 AI 编程年度报告、月度画像与 SVG 海报生成（[`v2.6.0`](https://github.com/study8677/Readme.skill/releases/tag/v2.6.0)）。<br/>*Local AI coding recap &amp; developer profile generator.* | `python3 skills/readme-skill/scripts/year_report.py --demo` |
| [**Agent_View_Controller-AVC**](https://github.com/study8677/Agent_View_Controller-AVC) | CLI Agent 原生可视化计划/图谱审查器（[`v0.5.0`](https://github.com/study8677/Agent_View_Controller-AVC/releases/tag/v0.5.0)）。<br/>*Native visual plan &amp; graph review layer for CLI agents.* | `brew install study8677/tap/avc` |
| [**llm-router**](https://github.com/study8677/llm-router) | OpenAI 兼容自托管智能路由网关（[`v0.1.1`](https://github.com/study8677/llm-router/releases/tag/v0.1.1)）。<br/>*Self-hosted OpenAI-compatible smart model router.* | `npm ci && npm run demo -- --check` |
| [**open-gpt-live**](https://github.com/study8677/open-gpt-live) | 开源实时语音 AI：自适应 VAD、延迟遥测、可打断 TTS 与 TypeScript WebSocket 网关。<br/>*Open-source realtime voice AI with adaptive VAD &amp; TS gateway.* | `pnpm install --frozen-lockfile && pnpm demo` |
| [**rename**](https://github.com/study8677/rename) | 自动重命名并跨 8 款工具检索 AI 编程会话（[`v1.0.1`](https://github.com/study8677/rename/releases/tag/v1.0.1)）。<br/>*Auto-rename &amp; search AI coding sessions across 8 tools.* | `pipx install git+https://github.com/study8677/rename.git` |
| [**Lling0000/OpenCMO**](https://github.com/Lling0000/OpenCMO) | 多 Agent 协作开源 AI 营销自动化系统（协作项目）。<br/>*Multi-agent open-source AI Chief Marketing Officer.* | [aidcmo.com](https://www.aidcmo.com/) |
| [**amux**](https://github.com/study8677/amux) | 跨 AI 编程工具（Codex / Antigravity 等）同步项目上下文与避坑记录。<br/>*Sync project context &amp; pitfalls across AI agent harnesses.* | `npm install && npm run build && npm link` |

### 🔬 Track 3 · 研究复现 (Research Reproducibility)

| Project | Description (CN / EN) | Reproducibility &amp; Archive |
| :--- | :--- | :--- |
| [**obscure-conjectures**](https://github.com/study8677/obscure-conjectures) | 数学、物理及交叉学科小众开放猜想攻克 Monorepo：纯 **Lean 4**（零 Mathlib）形式化验证 + Python/C++ 复现 + Codex 对抗审阅（[`v1.3.0`](https://github.com/study8677/obscure-conjectures/releases/tag/v1.3.0)）。<br/>*Monorepo of resolved open conjectures verified in standalone Lean 4 and audited by Codex CLI.* | [Zenodo DOI `10.5281/zenodo.24647793`](https://doi.org/10.5281/zenodo.24647793) |
| [**openrsi**](https://github.com/study8677/openrsi) | 开源递归自我改进（RSI）引擎：Harness-RSI（沙盒自改代码）+ Model-RSI（可验证自博弈与 RLVR 后训练）。<br/>*Open-source Recursive Self-Improvement engine for agents &amp; LLMs.* | `python3 scripts/inspect_results.py` |
| [**tvt-dos-agv-reproducibility**](https://github.com/study8677/tvt-dos-agv-reproducibility) | DoS 攻击下 AGV 强化学习控制的带版本 MATLAB 基准、24 次 Monte Carlo 试验数据与校验记录（[`revision-20261023`](https://github.com/study8677/tvt-dos-agv-reproducibility/releases/tag/revision-20261023)）。<br/>*Versioned MATLAB AGV DoS benchmark, metrics &amp; verification records.* | [`revisions/2026-10-23`](https://github.com/study8677/tvt-dos-agv-reproducibility/tree/main/revisions/2026-10-23) |
| [**post-training**](https://github.com/study8677/post-training) &amp; [**grpo-rlvr-llm-training**](https://github.com/study8677/grpo-rlvr-llm-training) | 大模型后训练（SFT / RLHF / DPO / GRPO / RLVR）方法沉淀与 Math23K LoRA 训练实验。<br/>*LLM post-training notes, alignment experiments &amp; GRPO RLVR runs.* | [Post-Training Index](https://github.com/study8677/post-training) |

---

## 🔧 Now & 🎯 Goals

- **AI-Native 全栈式开发 / Full-Stack AI-Native Dev**：用 AI 扩展个人能力边界，实现调研、产品、设计、前后端、测试协作的完整闭环。
- **0 到 1 产品构建 / 0-to-1 Product Building**：持续构建 AI Agent 产品与自动化工作流，探索「超级个体」到「超级团队」的真实生产方式。
- **方法论沉淀 / Open Methodology**：将 AI-native 实战经验整理为开源项目、技术文章与可复用工具。
- **求职与合作 / Opportunities**：准备秋招，欢迎邮件联系。实习经历：字节跳动、久胜科技、浮点奇迹、TeleAI、如身机器人、健康有益、双子智能、智蜂尋源、慧科讯业。
- **人生目标 / Life Goal**：好奇，勇敢，善良，自由。*Stay curious, be brave, and live with kindness and freedom.*

---

## 📟 最新文章 / Latest Articles

- [AI 时代超级团队的诞生](https://zhuanlan.zhihu.com/p/2049286608805959476)
- [没有被 AI 改造过的组织，做不出 AI-native 产品——从《置身钉内》说起](https://www.zhihu.com/question/2046261330911482494/answer/2048814881743320212)
- [前端服务里跑 while 式 Agent 为什么一定会堵？唯一正确的异步化方式（第一性原理）](https://zhuanlan.zhihu.com/p/1998863094571627207)
- [大模型如何降低幻觉：从不可消除，到可工程化控制](https://zhuanlan.zhihu.com/p/1990168444126136073)
- [模型自进化：个人记录](https://zhuanlan.zhihu.com/p/1988242610985398761)

<details>
<summary>更多文章 / More Articles ...</summary>

- [原价 $99/月的 AI 营销团队，我把它开源了（附完整部署教程）](https://zhuanlan.zhihu.com/p/2024146928254944159)
- [对于 agent，cli is anything，但是对于人而言，ui 必不可少](https://zhuanlan.zhihu.com/p/2016520128162981051)
- [面对超大规模复杂项目，如何用 Codex 破局（一）](https://zhuanlan.zhihu.com/p/2012646334969176684)
- [2026 年，搭建智能体最重要的绝不是选择框架，而是记忆（上下文管理）](https://zhuanlan.zhihu.com/p/2012307515518494710)
- [我做了一个"不爱打扰你"的 Agent：Steward，低风险事务自动推进，关键决策再找你](https://github.com/study8677/Steward)
- [通义千问3-VL三大创新点理解](https://zhuanlan.zhihu.com/p/1999493059822494413)
- [把 Claude Code "拆到只剩骨架"：用最少概念，亲手实现一个可运行的 AI Agent](https://zhuanlan.zhihu.com/p/1996907534523598562)
- [手撕MHA](https://zhuanlan.zhihu.com/p/1994838852712550501)
- [手撕 self-attention](https://zhuanlan.zhihu.com/p/1994351991137268667)
- [Prompt 该怎么上线？用顶级模型"校准"，再向生产模型降级 — promptlint](https://zhuanlan.zhihu.com/p/1990559650135965786)
- [DreamGym：用经验合成而非真实交互，扩展大模型 Agent 的学习能力](https://zhuanlan.zhihu.com/p/1989289589911883963)
- [我发现：大模型检索里，最划算的 Query Rewrite 不是"重写语义"，而是"只翻译"](https://zhuanlan.zhihu.com/p/1989007651019968938)

</details>

---

## 💌 联系方式 / Contact

- **Email**: [867762462f@gmail.com](mailto:867762462f@gmail.com)
- **Zhihu**: [二次函数](https://www.zhihu.com/people/fan-jing-wen-56-46)

## 📊 GitHub Stats

![GitHub Stats](./profile/stats.svg)

![Top Languages](./profile/top-langs.svg)
