---
title: "Edit Recommendation: Can LLMs Anticipate Edit Requests from Users, and When?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21155"
tags: ["EditRecBench", "编辑推荐", "决策模型门控"]
---

# Edit Recommendation: Can LLMs Anticipate Edit Requests from Users, and When?

论文定义编辑推荐任务并构建EditRecBench，用决策模型门控过滤难预测案例，展示建议pass@5提升12-25分。

[阅读原文](https://arxiv.org/abs/2611.21155)

## 内容

arXiv:2611.21155v1 Announce Type: new
Abstract: After a large language model (LLM) agent generates an artifact, users often send edit requests for it. This paper studies whether an LLM can anticipate these requests before they are sent. Such anticipation is useful in practice because it reduces the effort of user review and feedback. We formalize this task as edit recommendation and build EditRecBench, a benchmark for evaluating the performance of LLMs on this task, from real-world conversation logs in WildChat-4.8M. Through benchmarking and failure analysis, we identify a practical challenge that some cases are inherently difficult to predict in real-world settings. To address this, we introduce decision model-based gating to filter out cases where predictions are unlikely to be correct before they are presented to the user. Our trained model outperforms existing decision models and raises pass@5 among shown suggestions by 12--25 points at a gating threshold. Our code is available at https://github.com/ntt-dkiku/llm-edit-recommendation.
