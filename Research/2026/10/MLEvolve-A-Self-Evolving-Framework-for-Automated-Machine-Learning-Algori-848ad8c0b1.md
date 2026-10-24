---
title: "MLEvolve: A Self-Evolving Framework for Automated Machine Learning Algorithm Discovery"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.06473"
tags: ["MLEvolve", "MLE-Bench", "自进化Agent"]
---

# MLEvolve: A Self-Evolving Framework for Automated Machine Learning Algorithm Discovery

提出自进化多智能体框架MLEvolve，结合渐进式MCGS与回溯记忆，在MLE-Bench上半预算时间内取得最佳奖牌率并对数学算法优化任务超过AlphaEvolve。

[阅读原文](https://arxiv.org/abs/2606.06473)

## 内容

arXiv:2606.06473v2 Announce Type: replace-cross
Abstract: Large language model (LLM) agents are increasingly applied to long-horizon tasks such as scientific discovery and machine learning engineering (MLE), where sustained self-evolution becomes a key capability. However, existing MLE agents suffer from isolated exploration, inefficient experience reuse, and lack of hierarchical control, which together hinder long-horizon optimization. We present MLEvolve, an LLM-based self-evolving multi-agent framework for end-to-end machine learning algorithm discovery. By extending tree search to Progressive MCGS, MLEvolve enables cross-branch information flow through graph-based reference edges and gradually shifts the search from broad exploration to focused exploitation with an entropy-inspired progressive schedule. To allow the agent to evolve with accumulated experience, we introduce Retrospective Memory, which combines a cold-start domain knowledge base with a dynamic global memory for task-specific experience retrieval and reuse. For stable long-horizon iteration, we further decouple strategic planning from code generation with adaptive coding modes. Evaluation on MLE-Bench shows that MLEvolve achieves state-of-the-art performance across multiple dimensions including average medal rate and valid submission rate under a 12-hour budget (half the standard runtime). Moreover, MLEvolve also outperforms specialized algorithm discovery methods including AlphaEvolve on mathematical algorithm optimization tasks, demonstrating strong cross-domain generalization. Code is available at https://github.com/InternScience/MLEvolve.
