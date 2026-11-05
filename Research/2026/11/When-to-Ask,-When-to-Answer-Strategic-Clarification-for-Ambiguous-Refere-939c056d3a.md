---
title: "When to Ask, When to Answer: Strategic Clarification for Ambiguous Reference Resolution in Dialogue"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05517"
tags: ["BACE", "澄清提问", "指代消解"]
---

# When to Ask, When to Answer: Strategic Clarification for Ambiguous Reference Resolution in Dialogue

研究对话中的策略性澄清，提出BACE在冻结LM骨干上选择最优澄清问题数量。

[阅读原文](https://arxiv.org/abs/2611.05517)

## 内容

arXiv:2611.05517v1 Announce Type: cross
Abstract: For humans, referential disambiguation is a collaborative process involving clarification questions asked when they will meaningfully change the outcome. However, large language models (LLMs) have been shown to be biased toward premature answering, preferring definite single-turn responses over more clarification exchanges. In this paper, we study the problem of "strategic clarification" -- asking clarification questions in a reference game when their answers will narrow the set of candidate referents. We construct a controlled test environment from the SIMMC 2.1 dataset that records how many questions each ambiguous reference needs to be successfully resolved, and examine how baseline LLM behavior and common post-training methods ask clarifying questions vs. attempt to answer the referent. We also propose BACE (Belief-Aware Critic with Epistemic tracking), a lightweight action chooser method on top of a frozen LM backbone, and show that BACE more consistently chooses the optimal number of clarifying questions than methods such as GRPO and ArCHer.
