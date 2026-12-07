# agent-coding-workflow

[English](README.md) | 简体中文

一套不绑定特定厂商的**带硬门禁多 Agent 编码工作流规范**，适用于 **Grok Build**、**Codex**、**Claude Code**、**Cursor** 等 AI 编程代理的真实生产仓库开发。

核心思路是把「需求摸底、方案审批、隔离实现、独立只读审查、防回归沉淀」拆成清晰关卡，避免单个 Agent 在同一上下文里自写自审、无限循环或无审批改动线上代码。

## 核心特点

- **按体量 × 风险三档路由**：轻量快改（Small）、标准全栈功能（Auto）、高风险变更（资金/权限/外发/核心写入，自动升级双视角独立核查与深度只读审查）。
- **四条硬底线**：
  1. 实施计划获人工批准前，严格只读，不动业务代码。
  2. 实现者与评审者上下文物理隔离，同一变更最多审 2 轮，超时停循环交人工拍板。
  3. Git 提交/推送、生产发布、删数据、改权限、对外发消息一律单独明确授权。
  4. 纠错或审查打回的问题同次沉淀成机械检查（类型/Lint/守卫测试），存量欠账只减不增、新代码零新增。

## 模板清单

- [`templates/AGENTS.md`](templates/AGENTS.md)：可直接放入仓库根目录的通用 Agent 协作规范模板。
- [`templates/CODING-SKILL.md`](templates/CODING-SKILL.md)：分阶段编排与路由规程（可直接放进 `.agents/skills/`）。
- [`templates/REVIEW-CHECKLIST.md`](templates/REVIEW-CHECKLIST.md)：独立只读审查的「阻断级 / 建议级」判定清单。

## 开源协议

MIT License，详见 [LICENSE](LICENSE)。
