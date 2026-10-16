---
title: "Decomposing Brain-LLM Alignment with Interpretable Semantic Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21508"
tags: ["SCRIBE", "脑对齐", "语义表征"]
---

# Decomposing Brain-LLM Alignment with Interpretable Semantic Representations

用可解释语义表征SCRIBE分解LLaMA2-7B与大脑对齐，发现共享方差为主，具体性高的语义属性共享方差更大。

[阅读原文](https://arxiv.org/abs/2610.21508)

## 内容

arXiv:2610.21508v1 Announce Type: new
Abstract: Large language models (LLMs) predict neural responses during naturalistic language comprehension, but the linguistic information underlying this brain alignment remains difficult to interpret. We use SCRIBE, an interpretable contextual semantic representation spanning 65 neurocognitively grounded semantic properties, as a lens for decomposing the brain alignment of one LLM, LLaMA2-7B. Using variance partitioning between LLaMA2-7B and SCRIBE on naturalistic fMRI data from seven participants listening to narrative stories (Moth Radio Hour), we separate brain-predictive variance shared between the two representations from variance unique to each. We find that shared variance is the dominant component across the whole brain and language-related regions, while both representations also retain significant unique contributions. We then examine whether the concreteness of individual semantic properties relates to shared and SCRIBE-unique brain-predictive variance. Concrete properties show greater shared variance with LLaMA2-7B than abstract properties across the whole brain and most examined regions, whereas abstract properties do not show greater SCRIBE-unique variance. Finally, property ablations reveal that semantic contributions extend across multiple dimensions, with cumulative effects on both shared and SCRIBE-unique variance. Together, these results show that, for LLaMA2-7B on this dataset, a substantial portion of brain-LLM alignment is associated with interpretable semantic information, while revealing complementary brain-predictive semantic information beyond the LLaMA2-7B representation.
