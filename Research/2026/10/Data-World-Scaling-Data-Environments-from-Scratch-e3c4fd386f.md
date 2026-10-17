---
title: "Data World: Scaling Data Environments from Scratch"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21656"
tags: ["Data World", "数据环境", "Qwen3.6-35B"]
---

# Data World: Scaling Data Environments from Scratch

Data World多智能体引擎从机制合成数据环境与任务，RL训练在DataWorld-Bench提升7.06分。

[阅读原文](https://arxiv.org/abs/2610.21656)

## 内容

arXiv:2610.21656v1 Announce Type: new
Abstract: Data agents use code to process heterogeneous files and derive analytical insights. Scaling their training faces costly environment curation, privacy and intellectual-property restrictions, and difficulty verifying open-ended findings without known generative truth. Our core insight is to specify the world behind the files before generating the files themselves. We introduce Data World, a multi-agent engine that synthesizes environments, tasks, and rubrics from explicit mechanisms. Independent audits check target recoverability from observed files; rubrics support evaluation and RL rewards. Human preference-based curation for question realism selects 100 tasks across 50 held-out worlds and 16 domains for DataWorld-Bench. The engine also yields 2,135 training tasks from 1,037 disjoint worlds. Evaluation of ten frontier models shows that the benchmark remains challenging, particularly for insight discovery, with a consistent computation-insight gap. RL-zero training on the synthesized tasks produces DataWorld-35B-A3B from Qwen3.6-35B-A3B without trajectory distillation. Under matched evaluation, it improves over its base by 7.06 points on DataWorld-Bench, 14.28 on DAComp, 20.90 on DABstep-Hard, and 12.13 on JobBench, a broader occupational benchmark.
