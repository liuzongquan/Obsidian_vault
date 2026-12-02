---
title: "HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01122"
tags: ["HandsOffBench", "日常项目", "智能体评测"]
---

# HandsOffBench: Can Agents Autonomously Complete Everyday Projects from Start to Finish?

发布HandsOffBench，含32个日常项目与194项有状态服务；最强模型仅完成31.5%子任务，无一完成整个项目。

[阅读原文](https://arxiv.org/abs/2612.01122)

## 内容

arXiv:2612.01122v1 Announce Type: new
Abstract: Large language models are increasingly deployed as general-purpose assistants to fulfill everyday user requests across applications and services. As their performance on individual tasks improves, a central question is whether agents can reliably complete entire everyday projects without further human intervention. We introduce HandsOffBench, a benchmark comprising 32 everyday projects in a dynamic simulated world featuring 70 web applications, 194 stateful services, and code execution environments. Collected from individuals with diverse backgrounds, these projects require coordinating multiple subtasks across applications and services. Each project is adapted into an executable task with carefully designed subtask dependencies grounded in its practical requirements. These dependencies link later stages to earlier decisions, computed values, and generated artifacts, creating extended workflows whose execution can span thousands of steps. State checkers and rubric-based verifiers jointly assess subtask outcomes from the final environment state and generated artifacts, using an average of 195 scoring criteria per project. We evaluate a diverse set of frontier models covering different families, using both a minimal scaffold and widely used agent harnesses. The strongest evaluated model fully completes only 31.5% of subtasks with the minimal scaffold and 38.5% with harness support, and no configuration completes an entire project. To isolate the effect of execution horizon, we evaluate a subset of subtasks under identical scoring criteria and find substantially worse performance within complete projects than in isolation. These findings highlight the gap between subtask competence and reliable end-to-end completion of everyday projects, positioning HandsOffBench as a testbed for advancing model capabilities and agent harness design.
