---
title: "REACT: Representational Early Analysis and Control of Chain-of-Thought Trajectories"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.32113"
tags: ["REACT", "CoT安全", "激活干预"]
---

# REACT: Representational Early Analysis and Control of Chain-of-Thought Trajectories

对CoT早期隐状态做一次安全方向编辑，8B模型完全安全输出率由29.06%升至82.05%。

[阅读原文](https://arxiv.org/abs/2610.32113)

## 内容

arXiv:2610.32113v2 Announce Type: replace-cross
Abstract: Chain-of-thought (CoT) generation offers an opportunity to intervene before a reasoning model completes its answer. How does the safety effect of a single activation edit vary across early reasoning states, and what factors govern that variation? We study this question with REACT, a conditional activation intervention that learns a safety direction from paired safe and unsafe trajectories and applies it once to an early CoT hidden state. The model weights remain frozen, and all subsequent tokens are generated without further edits. To study timing, we train directions separately at each of the first five CoT positions and evaluate ungated edits with full post-edit regeneration. Across three DeepSeek-R1 distilled models, site-specific edits concentrate safety gains in the opening CoT tokens. Norm-matched controls on DeepSeek-R1-Distill-Llama-8B (8B) disentangle two factors behind this curve: holding an effective direction and edit budget fixed still yields much larger early ($t\_1$-$t\_5$) than later ($t\_6$-$t\_8$) gains, whereas the near-zero site-specific $t\_3$ gain reflects higher optimisation variance despite rising risk-probe AUROC. Forced prefixes shift the high-gain region with the opening context, and a four-arm intervention shows that ~98% of the net gain at $t\_2$ propagates through the changed next token. On the same 8B model, REACT raises the rate of fully safe CoT-answer outputs on StrongREJECT-273 from 29.06% to 82.05%, while keeping benign refusal and usefulness near baseline. An anonymized implementation is available at https://anonymous.4open.science/r/REACT\_official2-333B.
