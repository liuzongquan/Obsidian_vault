---
title: "Not X, but When: Diagnosing a Mandarin LLM Writing Tic through Contextual Appropriateness"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22249"
tags: ["不是X而是Y", "语用适度", "中文写作"]
---

# Not X, but When: Diagnosing a Mandarin LLM Writing Tic through Contextual Appropriateness

研究中文纠正式构式的语用适度性，发现五个商用模型使用密度为人类参考的2.5至9.2倍，52.8%属可用但非必需。

[阅读原文](https://arxiv.org/abs/2610.22249)

## 内容

arXiv:2610.22249v1 Announce Type: new
Abstract: Recurring expressions in model-written text are often treated as signatures of machine authorship, yet most of them serve legitimate functions. Whether such an expression is a tic depends on whether the model knows when it is called for. This judgment of appropriateness, central to communicative competence, remains largely unexamined for language models. We study it through the Mandarin corrective construction bushi X, ershi Y ("not X, but Y"). Drawing on Gricean pragmatics and corrective negation, we introduce a decision tree that classifies uses as substantive, optional, or defective by testing whether the context makes X a live alternative and whether rejecting X is informative. Five commercial models use the construction 2.5 to 9.2 times as densely as a human reference. Of 307 annotated uses, only 1.30% are defective while 52.8% are optional, that is, correct but unneeded, so models fall short in appropriateness far more often than in correctness. Several reward models favor the construction even over quality-matched variants, an LLM judge favors it even where the context does not license it, and both supervised fine-tuning and preference optimization tend to raise its frequency in open-weight models. We hope this work encourages the development of models attentive to the appropriateness of their expressions.
