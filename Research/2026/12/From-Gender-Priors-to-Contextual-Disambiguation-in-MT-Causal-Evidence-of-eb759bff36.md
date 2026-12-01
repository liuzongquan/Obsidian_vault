---
title: "From Gender Priors to Contextual Disambiguation in MT: Causal Evidence of Gender Encoding in Attention Heads"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38802"
tags: ["性别消歧", "注意力头", "机器翻译"]
---

# From Gender Priors to Contextual Disambiguation in MT: Causal Evidence of Gender Encoding in Attention Heads

通过注意力头消融提供因果证据，仅少数对女性信号敏感的注意力头主导上下文性别消歧。

[阅读原文](https://arxiv.org/abs/2611.38802)

## 内容

arXiv:2611.38802v1 Announce Type: new
Abstract: Machine translation offers a natural testbed for studying gender bias by making gender-related modeling decisions directly observable in translation outputs. When translating from languages with sparse gender marking into morphologically richer ones, correct gender realizations often depend on contextual cues (e.g., he/she) and require models to integrate context into their decision process. While recent work has shown that MT-specific post-training can improve contextual sensitivity at the output level, the internal mechanisms underlying these improvements remain unclear. We address this gap through a targeted attention-head ablation analysis in state-of-the-art MT-tuned Large Language Models. Our results provide causal evidence that gender disambiguation is mediated by a small subset of attention heads that are particularly responsive to feminine signals. Ablating them disproportionately disrupts feminine realizations, while masculine ones remain largely unaffected. This asymmetry is consistent with a correction mechanism, in which explicit contextual grounding is required to override a masculine default.
