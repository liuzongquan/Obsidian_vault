---
title: "Semantic Gravity Wells: Why Negative Constraints Backfire"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.08070"
tags: ["负向约束", "语义压力", "机制可解释性"]
---

# Semantic Gravity Wells: Why Negative Constraints Backfire

在Qwen2.5-7B上量化"不要用某词"类约束的失效，发现违规率随语义压力从5%升至44%，定位到22-27层。

[阅读原文](https://arxiv.org/abs/2601.08070)

## 内容

arXiv:2601.08070v2 Announce Type: replace
Abstract: Negative constraints (instructions of the form "do not use word X") represent a fundamental test of instruction-following capability in large language models. Despite their apparent simplicity, these constraints fail with striking regularity, and the conditions governing failure have remained poorly understood. This paper presents a mechanistic investigation of negative instruction failure in Qwen2.5-7B-Instruct. We introduce semantic pressure, a quantitative measure of the model's intrinsic probability of generating the forbidden word, and show that violation probability rises with pressure ($p = \sigma(-2.95 + 2.76 P\_0)$; $n=40{,}000$ samples from 2,500 prompts; prompt-bootstrap 95% CI for slope: [2.53, 3.01]), from 5% of samples at low pressure to 44% at high pressure. Comparing prompts of equal pressure, we find that the suppression induced by negative instructions is far weaker in failures: within pressure bins, the instruction lowers target probability by 0.63 less in failures than in successes (95% CI [0.61, 0.65]), and at low pressure it raises the target's probability in failures. The logit lens and direct logit attribution locate the divergence in layers 22-27, where feed-forward networks push toward the target more strongly in failures and attention pushes against it less. Activation patching shows that these late layers carry the instruction's effect in both directions. An attention-based "priming" signature does not distinguish failures from successes once its base rate is measured (90% vs. 93%); a probability-based one does (instruction raises target probability in 27% of failures vs. 13% of successes). Naming a forbidden word can prime the model to produce it, but most failures are better described as suppression that never takes hold in the final layers.
