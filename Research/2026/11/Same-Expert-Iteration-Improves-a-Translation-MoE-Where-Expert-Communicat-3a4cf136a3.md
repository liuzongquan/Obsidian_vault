---
title: "Same-Expert Iteration Improves a Translation MoE Where Expert Communication Does Not"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36726"
tags: ["MoE", "专家深度", "WMT翻译"]
---

# Same-Expert Iteration Improves a Translation MoE Where Expert Communication Does Not

在WMT14英德翻译上测试十种专家通信方案均无增益，同一专家连续两次在等FLOP下困惑度降7.4%。

[阅读原文](https://arxiv.org/abs/2611.36726)

## 内容

arXiv:2611.36726v1 Announce Type: cross
Abstract: Mixture-of-Experts (MoE) models scale through sparse expert routing, but experts process tokens independently. A natural hypothesis is that expert communication (learned topologies, message passing, or sequential chains) should improve performance. We test this on WMT14 En-De translation with a small decoder-only Transformer, evaluating ten communication approaches across seven axes. We find no clear evidence that any variant improves over standard MoE, though modest sample sizes limit power to detect small effects; several degrade validation perplexity. We hypothesize that message passing between parallel experts may duplicate the implicit mixing that the router's weighted output combination already performs. We then study a mechanism that instead changes the expert's input: applying the same router-selected expert twice in sequence. This modification, expert depth, achieves 7.4% lower validation perplexity at matched FLOPs and equal epochs across five seeds; a wall-clock-matched baseline trained longer reaches lower perplexity, so this is a FLOP-efficiency result, not a wall-clock one. Capacity ablations associate the gain with the second pass, not added width; representation analyses characterize it as a contracting, anti-aligned correction, not fixed-point refinement; and single-seed dense controls suggest the depth benefit at this scale is not MoE-specific. At a doubled FLOP budget, depth stacks productively with top-2 routing, outperforming a deeper dense model matched in FFN FLOPs (single seed), while adding inter-expert messages to this configuration yields no benefit in one matched-seed control, consistent with the mixing-redundancy hypothesis, though alternatives are not ruled out. In this setting, the value of sparse routing appears to lie in combining expert selection and diversity with deeper per-expert processing, not in explicit inter-expert communication.
