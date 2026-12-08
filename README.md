# AI OPC 方向咨询 Skill

面向想做 AI 副业或 AI 一人业务的人。带着一个模糊愿望或已有想法开始，AI 会每次问一个问题，用 Human 3.0 梳理现状，用奥德赛计划推演不同生活路线，再把每条路线落到客户、首单、AI 工作流、人工验收和一人产能。需要时，可比较五年收入情景和转全职条件。

## 快速开始

在 Codex 中，把包含 `SKILL.md` 的整个 `ai-opc-advisor` 文件夹放到工作区的 `.agents/skills/` 下，保留 `references/`。打开该工作区的新对话，输入以下任一句。发现 Skill 的位置与调用方式见 [Codex Skills 文档](https://learn.chatgpt.com/docs/build-skills)。

```text
$ai-opc-advisor 我想做 AI 副业，但还没有具体方向。请先采访我，每次问一个问题。
```

```text
$ai-opc-advisor 我想帮小型博物馆用 AI 整理公开展品资料。结合我的背景评估这个想法，最后给我三条路线和五年收入推演。
```

在支持 [Agent Skills](https://agentskills.io/specification) 的其他客户端，按其方式导入整个目录。普通聊天可以上传 `SKILL.md` 和 `references/` 中的指南，并请 AI 按正文指定的时机读取相应文件。

## 文件

- [`SKILL.md`](SKILL.md) 提供逐问访谈、四象限梳理、三条路线与试做流程。
- [Human 3.0 访谈与判断指南](references/human-3-interview.md) 提供追问线索、分级证据、变化阶段、能力区分和跨象限分析。
- [奥德赛路线与原型指南](references/odyssey-planning.md) 提供三种五年生活的设计方法、四项仪表与原型选择规则。
- [AI OPC 经营与交付指南](references/ai-opc-playbook.md) 提供客户验证、首单报价与获客、AI 工作流、人工验收和一人产能推演。
- [`references/income-scenarios.md`](references/income-scenarios.md) 提供收入定义、计算方法和完全虚构的算例。

这是一套独立改编的规划练习。思路来自 [Dan Koe 的 Human 3.0](https://thedankoe.com/letters/human-3-0-a-map-to-reach-the-top-1/) 和 [Designing Your Life 的奥德赛计划](https://designingyour.life/insights/the-magic-of-odysseys-prototyping-your-future-with-designing-your-life/)。
