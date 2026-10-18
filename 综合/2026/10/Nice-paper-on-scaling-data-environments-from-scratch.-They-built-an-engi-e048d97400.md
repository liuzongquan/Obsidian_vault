---
title: "Nice paper on scaling data environments from scratch.\n\nThey built an engine that creates data-analys..."
source: "elvis(@omarsar0)"
category: "综合"
score: 82
published: "2026-10-19T05:45:02+08:00"
link: "https://x.com/omarsar0/status/2111936617699332566"
tags: ["Data World", "数据环境合成", "强化学习"]
---

# Nice paper on scaling data environments from scratch.

They built an engine that creates data-analys...

论文提出Data World引擎从零生成数据分析环境与评分标准，RL训练使DABstep-Hard提升20.9分。

[阅读原文](https://x.com/omarsar0/status/2111936617699332566)

## 内容

Nice paper on scaling data environments from scratch.  
  
They built an engine that creates data-analysis environments from scratch. They apply RL, which adds 20.9 points on DABstep-Hard.  
  
Data World first writes down the mechanisms that generate a dataset, then produces the files, tasks, and grading rubrics. Because the generating process is known, open-ended findings can be checked, and independent audits confirm each answer can be recovered from the files.  
  
Training Qwen3.6-35B-A3B with RL on 2,135 of these tasks, with no distilled trajectories, also adds 14.28 points on DAComp and 12.13 on JobBench.  
  
The benchmark finding is just as useful. Ten frontier models compute the right numbers more often than they draw the right conclusion from them.  
  
[arxiv.org/abs/2610.21656](https://arxiv.org/abs/2610.21656)  
  
Chat with Paper: [academy.dair.ai/papers/data-wo…](https://academy.dair.ai/papers/data-world-scaling-data-environments-from-scratch-2610.21656)

![Tweet Image](https://pbs.twimg.com/media/HU8bKTIaEAAneQe.jpg)

💬7🔄2❤️18👀1577📊9
