---
title: "Misinformation Propagation in Benign Multi-Agent Systems"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.16710"
tags: ["多智能体", "错误信息", "MINT"]
---

# Misinformation Propagation in Benign Multi-Agent Systems

研究良性多智能体系统中错误信息传播，构建MINT数据集，辩论仅在错误多数时起效。

[阅读原文](https://arxiv.org/abs/2606.16710)

## 内容

arXiv:2606.16710v2 Announce Type: replace-cross
Abstract: Multi-agent systems (MAS) are credited with solving complex problems, yet their agents routinely act on context that may be false. Prior work shows single LLMs are swayed by false context, and MAS can be compromised by adversarial agents persuading peers. We study the benign case: agents follow one protocol, none intends to deceive, but some read a misleading passage. We study it with MINT, 10,278 LLM-written misinformation passages in eight styles, testing three open-weight models on commonsense reasoning, knowledge QA, and moral judgment. A relevant false passage costs a single agent 0.12-0.43 accuracy; irrelevant or content-free passages typically cost at most 0.06. Debate looks robust because uninformed agents outnumber misinformed ones. With one of three misinformed, it is no better than choosing the majority over equally exposed independent samples. Interaction helps only with a misinformed majority, recovering up to 0.24 accuracy over voting (0.29 under consensus). A one-sentence unreliability warning recovers up to 0.18 accuracy under voting (0.28 under consensus), at no significant cost under voting when context is true. Robustness should be judged against exposure-matched baselines, with prompt-level skepticism as cheap first defense.
