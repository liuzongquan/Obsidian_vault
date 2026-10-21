---
title: "Does Unlearning Survive Collaboration? Robust Unlearning for Shared-Model LLM Teams"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25731"
tags: ["机器遗忘", "LLM团队", "ACU"]
---

# Does Unlearning Survive Collaboration? Robust Unlearning for Shared-Model LLM Teams

发现LLM团队协作会削弱遗忘效果，提出聚合条件遗忘ACU，将TOFU全轨迹恢复率从41.8%降至19.3%。

[阅读原文](https://arxiv.org/abs/2610.25731)

## 内容

arXiv:2610.25731v1 Announce Type: new
Abstract: LLM unlearning is essential for removing sensitive or unwanted knowledge while preserving useful capabilities. As LLM teams are increasingly used to solve complex problems, forgetting must remain effective during collaboration. Despite advances in forgetting effectiveness, efficiency, and robustness to relearning, team deployment remains underexplored. We find that collaboration weakens forgetting: final-answer evaluations miss recoverable evidence in team messages, including complementary clues supporting joint recovery. We establish theoretically and confirm empirically that controlling final answers or individual messages does not ensure low recovery from their combination. To address this challenge, we propose Aggregation-Conditioned Unlearning (ACU). ACU trains a shared model using reconstruction feedback from individual and pooled messages, prioritizes views with higher recovery risk, and uses replacement-based credit assignment while protecting direct and collaborative utility. TOFU evaluates trajectory-level recovery, while WMDP-bio tests native forgetting and retained utility. On TOFU, ACU lowers full-trajectory recovery from 41.8% to 19.3% in ROUGE-L recall and factual recovery from 34.2% to 18.7% versus output-supervised training, with comparable retained-task performance. These results demonstrate that ACU curbs information leakage in LLM teams and generalizes across team sizes and readers.
