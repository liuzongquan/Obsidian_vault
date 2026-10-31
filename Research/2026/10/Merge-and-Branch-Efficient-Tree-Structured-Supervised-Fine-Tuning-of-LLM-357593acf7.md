---
title: "Merge and Branch: Efficient Tree-Structured Supervised Fine-Tuning of LLMs for Recommendation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37973"
tags: ["Merge and Branch", "树结构SFT", "生成式推荐"]
---

# Merge and Branch: Efficient Tree-Structured Supervised Fine-Tuning of LLMs for Recommendation

将推荐SFT组织成浅宽树，压缩历史为少量token并分支预测多个目标，配树形FlashAttention提升训练解码效率。

[阅读原文](https://arxiv.org/abs/2610.37973)

## 内容

arXiv:2610.37973v1 Announce Type: cross
Abstract: LLM-based generative recommendation reads long, text-rich interaction histories but generates only short semantic identifiers (SIDs). This asymmetry makes supervised fine-tuning inefficient: encoding the history is expensive, yet each history usually provides supervision for only one target. We present Merge and Branch (M&B) to reduce input cost and learn more from each encoded history. Merge compresses each historical item's SID and text into a small number of learned tokens. Branch uses the compressed history to predict multiple target SIDs. To share history computation while keeping these targets independent, M&B organizes each example as a shallow, wide tree. We develop tree FlashAttention to execute this layout efficiently, processing the shared history once and propagating gradients from every branch for end-to-end training. A tree-structured key/value cache extends history sharing to constrained decoding. Experiments on public benchmarks show that M&B outperforms strong recommendation baselines while substantially improving training and decoding efficiency.
