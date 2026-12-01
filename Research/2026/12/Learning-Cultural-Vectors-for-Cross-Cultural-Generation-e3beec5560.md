---
title: "Learning Cultural Vectors for Cross-Cultural Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40086"
tags: ["文化向量", "扩散模型", "CAP/DGM"]
---

# Learning Cultural Vectors for Cross-Cultural Generation

研究文化向量控制文生图文化对齐，提出CAP与DGM减少文化干扰并提升未见国家泛化。

[阅读原文](https://arxiv.org/abs/2611.40086)

## 内容

arXiv:2611.40086v1 Announce Type: new
Abstract: Text-to-image diffusion models often struggle to faithfully represent diverse cultural contexts. We study culturally grounded image generation through cultural vectors, defined as the difference between model parameters fine-tuned on culturally grounded data and their pre-trained counterparts. First, we show that scaling cultural vectors at inference time controls the trade-off between cultural alignment, exaggeration, and hallucination. This enables learning cultural vectors from synthetic data while mitigating the exaggerated cultural depictions that may arise from biases in the synthetic images. Second, our analysis reveals that cultural knowledge is primarily encoded in deeper U-Net blocks, while activation-space analysis reveals a strong shared structure across countries. Finally, we investigate the compositionality of cultural vectors. We find that unlike prior work on task arithmetic, naively combining cultural vectors fails to produce meaningful multi-cultural behavior due to strong interference across cultures and degrades generalization to unseen countries. To reduce cultural interference, we introduce Cultural Activation Preservation (CAP), which encourages the preservation of other cultures' representations during training and improves compositionality. To improve generalization to unseen countries, we further introduce Descriptor-Guided Merging (DGM), a culturally aware approach that leverages textual descriptors to estimate cross-cultural similarities and merge cultural vectors. DGM improves both Task Arithmetic and TIES, with TIES+DGM achieving the lowest mean rank in human evaluation and ranking first in 10 of 11 countries.
