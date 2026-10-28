---
title: "Do AI Scientists Know What's New?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36511"
tags: ["ClaimNov", "新颖性检测", "ICLR"]
---

# Do AI Scientists Know What's New?

提出claim级新颖性评估框架与ClaimNov模块，在1060个提案上以1.5%误报率捕获97%伪装论文，并降低LLM评审误报。

[阅读原文](https://arxiv.org/abs/2610.36511)

## 内容

arXiv:2610.36511v1 Announce Type: cross
Abstract: A major challenge facing AI scientific discovery pipelines is how to determine when a generated idea is meaningfully novel. Ideally, novelty checks in these pipelines must be able to reject non-novel ideas while not rejecting too many novel ideas, and they should also be able to distinguish which parts of a proposal are non-novel, as opposed to opaquely discarding entire proposals. We design an analytical framework for evaluation of novelty checks with temporal ground truth at both the proposal- and claim-level, using four datasets of 1,060 proposals built from published papers, reviewer disputes, and generated ideas matching ones the field went on to publish. Auditing existing novelty checks with this framework, we find that checks with high rejection rates on non-novel work also tend to have high false alarms on ideas that are later realized by human researchers, and observe that checks built to evaluate proposals as a whole can point to claim-level prior art only by rejecting the whole proposal. We therefore introduce ClaimNov, a fine-grained, interpretable claim-level novelty module. ClaimNov catches 97% of disguised papers at a 1.5% false-alarm rate, and its claim-level novelty profile cuts the LLM judge's false alarms from 11.8% to 1.5%. Because its verdict rests on claim-level evidence, ClaimNov also keeps proposals that build on established contributions, rejecting only 3% of ICLR-accepted proposals with a reviewer-disputed contribution and keeping 91 of 100 novel proposals with one spliced prior contribution, against 76 for the strongest existing check. Code and data are available at https://github.com/emmatliu/claimnov.
