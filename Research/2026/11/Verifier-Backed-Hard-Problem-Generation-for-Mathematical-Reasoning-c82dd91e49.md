---
title: "Verifier-Backed Hard Problem Generation for Mathematical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06660"
tags: ["VHG", "数学题生成", "验证器"]
---

# Verifier-Backed Hard Problem Generation for Mathematical Reasoning

提出验证器支撑的三方自博弈VHG，联合以有效性与难度奖励生成高难数学题。

[阅读原文](https://arxiv.org/abs/2605.06660)

## 内容

arXiv:2605.06660v2 Announce Type: replace-cross
Abstract: Large Language Models (LLMs) demonstrate strong capability in solving scientific and mathematical problems, yet they struggle to produce valid and challenging novel problems -- an essential component for advancing LLM training and enabling autonomous scientific research. Existing problem generation approaches either depend on expensive human expert involvement or adopt naive self-play paradigms, which frequently yield invalid problems due to reward hacking. This work introduces VHG, a verifier-backed hard problem generation framework built upon three-party self-play. By integrating an independent verifier into the conventional setter-solver duality, our design constrains the setter's reward to be jointly determined by problem validity (evaluated by the verifier) and difficulty (assessed by the solver). We instantiate two verifier variants: a Hard symbolic verifier and a Soft LLM-based verifier, with evaluations conducted on indefinite integral tasks and general mathematical reasoning tasks. Experimental results show that VHG substantially outperforms all baseline methods by a clear margin. Our code is available at https://github.com/Miaow-Lab/VHG.
