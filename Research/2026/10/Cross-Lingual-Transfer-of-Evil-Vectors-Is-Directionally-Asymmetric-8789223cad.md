---
title: "Cross-Lingual Transfer of Evil Vectors Is Directionally Asymmetric"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17880"
tags: ["evil向量", "跨语言迁移", "方向不对称"]
---

# Cross-Lingual Transfer of Evil Vectors Is Directionally Asymmetric

研究发现evil人格向量跨语言迁移方向不对称，高资源语言向量可有效引导低资源输入。

[阅读原文](https://arxiv.org/abs/2610.17880)

## 内容

arXiv:2610.17880v1 Announce Type: cross
Abstract: Persona vectors are linear directions in the residual-stream activations of LLMs that encode behavioral traits and enable fine-grained control over model behavior. Among them, the evil persona vector is particularly relevant to understanding harmful behavior, jailbreak vulnerabilities, and the unlearning of harmful knowledge. Yet whether this vector reflects a genuinely cross-lingual concept, rather than an artifact of its extraction language, remains untested. We conduct a systematic evil-vector transfer study across two high-resource languages (English, Spanish) and two low-resource languages (Swahili, Telugu) on four open-source instruction-tuned LLMs, and find that transfer is directionally asymmetric. Evil vectors are harder to obtain reliably from low-resource languages, and the resulting vectors are largely ineffective at steering, even within their own language. In contrast, vectors extracted from high-resource languages transfer effectively to low-resource inputs while largely preserving general knowledge, as measured by MMLU. Geometric analysis further supports this pattern: evil vectors from the two high-resource languages are closely aligned, whereas low-resource vectors align only weakly with this shared direction. These results suggest that a shared cross-lingual evil direction exists and, once reliably extracted from a high-resource language, can be reused to steer behavior in low-resource languages without additional per-language data collection.
