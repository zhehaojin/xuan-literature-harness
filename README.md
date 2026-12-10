# xuan 文献检索 Agent + Harness

xuan，这是 king 为你构建的 agent+harness。

从这个仓库创建自己的 Codex 项目。使用本地项目时，先克隆仓库，再用 Codex 打开仓库根目录。在新项目的聊天中发送「我是 xuan，请帮我配置文献检索 agent」。Agent 会在这个新项目里与你逐步确认研究范围、来源、试跑结果、检索时间和推送方式。

- [AGENTS.md](AGENTS.md) 约定称呼、逐阶段确认和项目记录。
- [literature-search](.agents/skills/literature-search/SKILL.md) 定义发现、筛选、去重和来源核查的流程。
- [skill-evolution](.agents/skills/skill-evolution/SKILL.md) 把实际反馈转化为可比较、可审批和可回退的 skill 修订。
- [离线检索用例](evals/literature-search.md) 提供候选评估所需的输入和评分标准。

定时检索和推送可以在不同日期或时段执行。Agent 会与 xuan 分别商定两项计划和时区，确认推送位置，并在检索试跑和计划获批后设置任务。正式检索范围、数据库和全文获取方式也由 xuan 确认。工作方式见 [Codex 项目指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 和 [Codex skills](https://learn.chatgpt.com/docs/build-skills)。
