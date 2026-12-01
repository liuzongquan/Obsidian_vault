---
title: "Not as Specialized as You Think: Auditing In-Domain Retention after VLM Post-Training"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38139"
tags: ["IDRA", "VLM后训练", "域内保持"]
---

# Not as Specialized as You Think: Auditing In-Domain Retention after VLM Post-Training

提出IDRA审计框架，揭示VLM领域微调后在同领域未见任务上出现技能退化与负迁移。

[阅读原文](https://arxiv.org/abs/2611.38139)

## 内容

arXiv:2611.38139v1 Announce Type: new
Abstract: Post-training is widely used to leverage the broad capabilities of state-of-the-art vision-language models (VLMs) and adapt them to the specific needs of specialized domains, yet the impact of such adaptation on model generalizability within the target domain as a whole remains incompletely understood. Improving performance on the tasks used for adaptation does not establish successful domain specialization: the resulting model can become less capable than its general-purpose counterpart on new tasks within the same domain, which self-defeats the purpose of adaptation. To make this effect measurable, we introduce the In-Domain Retention Audit (IDRA), a training and evaluation framework that exposes these hidden costs by assessing what adapted models retain or forget alongside what they learn. IDRA systematically excludes one task from adaptation, trains on the remaining tasks, and rotates the exclusion across independent runs, measuring changes relative to the original model. We instantiate IDRA across three visually and conceptually distinct domains -- surgery, underwater imagery, and remote sensing -- and compare supervised fine-tuning (SFT), Group Relative Policy Optimization (GRPO), and on-policy self-distillation (OPSD). Our audit surfaces in-domain skill degradation that evaluations on targeted tasks can miss. SFT can achieve large gains but also severe negative transfer, whereas GRPO generally limits degradation without consistently maximizing positive transfer. OPSD also shows mixed transfer behavior, improving some unseen tasks while substantially degrading others. By making these shortcomings measurable, IDRA establishes a practical basis for evaluating successful specialization through both capability acquisition and in-domain retention while challenging the assumption that task-specific post-training necessarily produces broader domain specialization.
