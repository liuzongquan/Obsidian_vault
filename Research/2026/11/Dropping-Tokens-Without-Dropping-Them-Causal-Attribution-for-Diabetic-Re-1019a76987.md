---
title: "Dropping Tokens Without Dropping Them: Causal Attribution for Diabetic Retinopathy"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11547"
tags: ["DR归因", "注意力分解", "因果解释"]
---

# Dropping Tokens Without Dropping Them: Causal Attribution for Diabetic Retinopathy

分解ViT注意力为贡献与拉力图，在糖网数据集验证拉力图更具因果忠实性。

[阅读原文](https://arxiv.org/abs/2611.11547)

## 内容

arXiv:2611.11547v1 Announce Type: new
Abstract: In this work, we investigate whether attention-based attribution maps in a vision transformer provide causal explanations for diabetic retinopathy (DR) classification. We introduce a principled decomposition of attention into two attribution maps: the contribution ($c\_t$), which satisfies the completeness axiom in explainable artificial intelligence (xAI), and the pull ($p\_t$), which quantifies causal explanations. We define an identity relating $c\_t$ and $p\_t$ that characterizes when $c\_t$ fails to capture causality. We test whether each map is causally faithful on the MAPLES-DR dataset by dropping/inserting tokens, and report Necessity ($N$), Sufficiency ($Su$), and Faithfulness Correlation ($FC$). The pull $p\_t$ achieves the highest causal alignment ($FC = 0.53$, $N = 0.71\%$, $Su = 3.0\%$), outperforming Attention Rollout, Grad-CAM, and AttnLRP. Occlusion retains better sufficiency ($Su = 1.6\%$) but is about 800 times slower. Furthermore, on MAPLES-DR, $p\_t$ achieves $70\%$ of the average precision (AP) of HRDecoder, a state-of-the-art supervised lesion segmentation model, despite the absence of pixel-level supervision. Together, these findings show that the pull $p\_t$ and the contribution $c\_t$ form computationally efficient attribution maps for reliable causal interpretation in safety-critical medical diagnostics. The code and demo are available at https://github.com/pramath-haritz/dr-xai.
