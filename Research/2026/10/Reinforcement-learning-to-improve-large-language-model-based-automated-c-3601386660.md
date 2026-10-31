---
title: "Reinforcement learning to improve large language model-based automated code compliance systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.22402"
tags: ["P4IR", "GRPO", "建筑规范"]
---

# Reinforcement learning to improve large language model-based automated code compliance systems

SFT后接GRPO优化规则中间表示，代码合规生成树编辑距离最高降低21.3%，显著减少误报。

[阅读原文](https://arxiv.org/abs/2606.22402)

## 内容

arXiv:2606.22402v2 Announce Type: replace-cross
Abstract: Large language model (LLM)-based approaches for automated code compliance (ACC) of building regulations are prone to generating incorrect and hallucinated computer-processable rules. This paper introduces P4IR, a two-stage framework that uses supervised fine-tuning (SFT) to instill domain knowledge in an LLM, followed by Group Relative Policy Optimization (GRPO) to improve the accuracy of the generated intermediate representations in the form of high-level code skeletons. The framework achieved final reductions of up to 21.3% and 41.0% in tree edit distance and token-level Levenshtein distance respectively, relative to the SFT baselines. Comparative analysis demonstrates that this approach in a zero-shot setting outperforms leading LLMs in both code structure and semantics, evaluated via few-shot prompting. Additionally, the GRPO stage produced a statistically significant reduction in false positives. By combining SFT with GRPO to optimize directly for domain-specific objectives, this approach offers a path toward more accurate and reliable LLM-based ACC systems.
