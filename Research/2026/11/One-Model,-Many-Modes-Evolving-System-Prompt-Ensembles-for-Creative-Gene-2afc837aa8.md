---
title: "One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34760"
tags: ["SEPO", "系统提示集成", "创意生成"]
---

# One Model, Many Modes: Evolving System Prompt Ensembles for Creative Generation

论文提出免训练SEPO，进化系统提示集成并在推理时采样，在12个创意生成设置中8个综合排名第一。

[阅读原文](https://arxiv.org/abs/2611.34760)

## 内容

arXiv:2611.34760v1 Announce Type: cross
Abstract: Preference-aligned LLMs can exhibit mode collapse, concentrating their output distributions around a narrow set of high-reward responses. This limits creative generation, which requires quality, novelty, and diversity. Existing test-time methods often emphasize diversity, giving less attention to whether individual responses are both high-quality and novel. This distinction matters in practical use, where users may seek a single compelling, original response. We formalize creative generation as a multi-objective distributional optimization problem and introduce SEPO, a training-free framework for System Prompt Ensemble Optimization. The framework combines prompt evolution with greedy max-min selection to identify behaviorally distinct system prompts under a quality constraint, then uniformly samples one prompt per response at inference time. Across four creative generation tasks with increasing quality requirements and three open-weight models, SEPO ranks first in 8 of 12 settings on the harmonic mean of quality, diversity, and novelty, while no baseline leads in more than two. On average, it raises LLM-judged diversity from 1.92 to 3.43 and novelty from 1.00 to 3.34 over base sampling (1-5 scale), with quality decreasing from 3.72 to 3.30. We further show that expanding the optimized ensemble increases separation among prompt-conditioned response distributions. These results support system prompt ensemble optimization as a promising approach to improving LLM creativity at inference time.
