---
title: "ComputeWise: Measuring and Fixing GPU Waste by AI Research Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31027"
tags: ["ComputeWise", "GPU浪费", "研究智能体"]
---

# ComputeWise: Measuring and Fixing GPU Waste by AI Research Agents

构建模拟GPU基准测量AI研究智能体的GPU浪费，发现仅52%时间用于必要工作。

[阅读原文](https://arxiv.org/abs/2611.31027)

## 内容

arXiv:2611.31027v1 Announce Type: new
Abstract: AI agents are given GPUs to do AI research on their own. Do they use those GPUs well? A busy GPU does not tell us, because it can be busy with work the answer did not need. This matters, because the tokens the agent spends cost almost nothing next to the GPUs its experiments run on, so using those GPUs better has a huge impact. So we built ComputeWise, an open benchmark of research tasks on which this waste can be measured and reduced. For it we developed our own simulated GPU, which replays recorded runs to the agent's code. With no real GPU needed, we ran hundreds of experiments, far more than would be reasonable on real GPUs. With no help, the agents put only 52% of their GPU time into work the answer needed. Another 22% went to work it did not need, and 26% sat idle. Asking the agent to finish the work faster, telling it to keep every GPU busy, or giving it a job scheduler does not fix this. So we built an open-source harness, part prompting and part deterministic code. Across five models, it removed over 80% of the extra time to the answer.
