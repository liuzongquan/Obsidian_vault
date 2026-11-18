---
title: "Can Power Draw Constrain Covert Compute? Limits of Analogue Verification for AI Governance"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.07476"
tags: ["算力验证", "功耗测量", "A100"]
---

# Can Power Draw Constrain Covert Compute? Limits of Analogue Verification for AI Governance

推导功耗侧信道可隐藏算力比例的闭式上界，A100实测最坏情况为1.16，单一功耗验证约束弱。

[阅读原文](https://arxiv.org/abs/2610.07476)

## 内容

arXiv:2610.07476v2 Announce Type: replace-cross
Abstract: Frontier AI treaties or agreements on limiting computation require external verification; an external auditor must be able to confirm how much computation actually ran and that parties are adhering to the agreement. Analogue, off-chip measurements such as power draw provide an information channel for verification. It is unknown how well these analogue channels can constrain the amount of computation against an adversary who actively tries to subvert the audit. We derive a closed form for $\beta$, the largest hidden computation a power trace cannot exclude, as a fraction of the declared machine capacity. Measurements on NVIDIA A100 GPUs give $\beta = 1.16$ in the worst case, while an adversarial matched-energy schedule hides at least $0.41$. Analogue power measurements alone therefore constrain compute weakly. Additional restrictions granted by the threat model, such as the ability of the verifier to re-execute the declared work at an observed operating point, let the verifier push $\beta$ down to $0.059$ in the maximally restricted case. This gives a quantitative estimate of what analogue measurements can contribute to compute verification.
