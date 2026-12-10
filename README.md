# xuan 文献检索 Agent + Harness

xuan，这是 king 为你构建的 agent+harness。

**Agent 是一个帮你找论文的助手。** 比如你想了解「短视频会不会影响大学生的阅读习惯」，直接把这个问题告诉它。它会帮你把问题变成可以搜索的关键词，找出相关论文，把链接、内容简介和挑选理由发给你。它只看到了论文摘要时，也会告诉你。

**Harness 是助手做事时要遵守的规则。** 去哪里找、隔多久找一次、什么时候把结果发给你，都由你和助手一起商量。如果找到的论文偏题，你可以告诉它哪里对不上。它会试试新的找法，给你看区别，等你同意后再采用。

用这个仓库创建自己的 Codex 项目后，在新项目的聊天中发送「我是 xuan，请帮我开始找论文」。助手会先听你想了解什么，再分几次与你聊清楚去哪儿找、怎样挑选，以及什么时候给你发结果。

想加功能时，直接说你希望它帮你做什么。助手会和你聊清楚用法，先去 GitHub 看有没有现成的做法，讲清楚它能帮到哪一步，等你同意后再动手。

- [AGENTS.md](AGENTS.md) 约定称呼、逐阶段确认和项目记录。
- [literature-search](.agents/skills/literature-search/SKILL.md) 定义发现、筛选、去重和来源核查的流程。
- [skill-evolution](.agents/skills/skill-evolution/SKILL.md) 把实际反馈转化为可比较、可审批和可回退的 skill 修订。
- [离线检索用例](evals/literature-search.md) 提供候选评估所需的输入和评分标准。

定时检索和推送可以在不同日期或时段执行。Agent 会与 xuan 分别商定两项计划和时区，确认推送位置，并在检索试跑和计划获批后设置任务。正式检索范围、数据库和全文获取方式也由 xuan 确认。工作方式见 [Codex 项目指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md) 和 [Codex skills](https://learn.chatgpt.com/docs/build-skills)。
