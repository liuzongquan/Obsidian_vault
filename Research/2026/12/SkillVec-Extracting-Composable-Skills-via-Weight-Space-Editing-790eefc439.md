---
title: "SkillVec: Extracting Composable Skills via Weight-Space Editing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02295"
tags: ["SkillVec", "LoRA组合", "权重编辑"]
---

# SkillVec: Extracting Composable Skills via Weight-Space Editing

提出从独立LoRA适配器提取可组合技能向量，六技能组合平均70.5%，比合并基线高9.2点。

[阅读原文](https://arxiv.org/abs/2612.02295)

## 内容

arXiv:2612.02295v1 Announce Type: new
Abstract: General-purpose LLM agents are increasingly expected to perform complex tasks that necessitate combining multiple specialized capabilities, which may be learned independently. While parameter-efficient adaptation methods such as LoRA offer a practical way to internalize individual skills as lightweight parameter updates, these adapters are not necessarily composable---directly combining them often suffers from negative interference. We introduce SkillVec, a method for extracting skill representations from independently trained LoRA adapters that naturally support composition. Our approach exploits the asymmetric structure of LoRA weight updates to remove sensitivity to common input directions and, when multiple training runs are available, preserve output directions that are consistently learned across these runs. Each skill vector is extracted independently and can be combined with others through simple addition without further training or coordination. We evaluate the effectiveness of SkillVec by composing a set of six diverse skills across six open-weight language models. SkillVec attains an average score of 70.5%, outperforming the strongest evaluated model merging baseline by 9.2 points while retaining approximately 96% of the base models' original performance on general knowledge and reasoning benchmarks. Furthermore, we demonstrate that independently trained telecom-support and multilingual skills can cooperate within a joint task (i.e., operating telecom tools and communicating in a specific language), achieving higher joint success than both merging baselines and joint multitask training across the base models we evaluate on.
