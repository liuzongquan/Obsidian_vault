---
title: "MU-FIQA: Verification-Margin Supervision and Dual-Stream Fusion for Face Image Quality Assessment"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04166"
tags: ["FIQA", "人脸质量", "验证间隔监督"]
---

# MU-FIQA: Verification-Margin Supervision and Dual-Stream Fusion for Face Image Quality Assessment

MU-FIQA以校准验证间隔为监督训练无参考人脸质量评估，丢弃最低质量30%使多数据集FNMR降62%至94%。

[阅读原文](https://arxiv.org/abs/2612.04166)

## 内容

arXiv:2612.04166v1 Announce Type: new
Abstract: Face image quality assessment (FIQA) should predict the utility of a biometric sample rather than only its visual fidelity. We present MU-FIQA, a no-reference FIQA model trained without manual quality labels. Its supervision is a calibrated verification margin: frozen AdaFace IR-101 and ArcFace R50 teachers compare a degraded observation with a leave-one-out prototype of its identity and with its five most similar impostor prototypes. Twelve controlled operators at ten severities form 1.2 million deterministic virtual training samples, generated on demand from 10,000 CASIA-WebFace references. The predictor combines an ArcFace-initialized recognition stream with a Laplacian artifact stream; pooled multi-scale statistics are fused by a compact Transformer and trained with confidence-weighted regression, ranking, correlation, trajectory, and uncertainty losses. The selected model reaches validation Spearman correlation 0.8055. Without benchmark retraining, it ranks first among five methods on XQLFW by normalized error-versus-discard pAUC (0.2170), second on CPLFW (0.0882) and CFP-FP (0.0087), and third on LFW (0.0241). Discarding the lowest-quality 30% of mated comparisons reduces FNMR by 62.4%, 70.6%, and 94.4% on XQLFW, CPLFW, and CFP-FP, respectively. Evaluation with an additional MagFace matcher retains these ranks. Focused single-seed ablations do not establish the necessity of the artifact stream, trajectory loss, or agreement weighting; two compound-corruption tests retain useful quality-based rejection. Teacher dependence and controlled-capture validity remain unresolved.
