---
title: "feat: add skill feedback reference to every skill"
source: "Cloudflare skills"
category: "Developer"
score: 60
published: "2026-10-28T00:25:48+08:00"
link: "https://github.com/cloudflare/skills/commit/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b"
tags: ["Cloudflare", "技能反馈", "GitHub Issue"]
---

# feat: add skill feedback reference to every skill

为每个Agent技能新增反馈说明，指导Agent起草并提交结构化GitHub issue。

[阅读原文](https://github.com/cloudflare/skills/commit/0e09df4cdbd66350c9d4d3b07e888fc58b3d229b)

## 内容

```
feat: add skill feedback reference to every skill

When a skill gives incorrect, outdated, or missing guidance, agents had no
instructions for reporting it, so the problem stayed with the user. Each
skill now includes references/skill-feedback.md, which tells the agent to
ask the user, draft a GitHub issue on cloudflare/skills with a structured
field table, review it with the user, and post it with a
`skill-feedback: <skill>:` title prefix. Each SKILL.md links to it.

The reference is copied into every skill because skills can be installed
individually.
```
