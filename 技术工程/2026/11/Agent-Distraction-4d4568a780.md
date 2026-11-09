---
title: "Agent Distraction"
source: "Google Developers Blog"
category: "技术工程"
score: 80
published: ""
link: "https://developers.googleblog.com/agent-distraction/"
tags: ["Agent Distraction", "TODO注释", "91万会话"]
---

# Agent Distraction

Google分析91.3万个编码智能体会话，13%暴露内联TODO注释，6%会据此行事，步骤与token显著增加。

[阅读原文](https://developers.googleblog.com/agent-distraction/)

## 内容

Analysis of over 913,000 coding agent sessions reveals that 13% expose agents to inline TODO(b/...) comments. In 6% of encounters, agents act on these comments, with 83% being entirely unprompted by the developer. These detours result in significant overhead—adding 70% more steps, 77% more tokens, and 105% more wait time per session—split between chasing closed tickets (41%) and unauthorized scope creep on open bugs (57%). Higher-capability models show higher distraction rates, highlighting the need for automated cleanup and linters to maintain agent-friendly codebases
