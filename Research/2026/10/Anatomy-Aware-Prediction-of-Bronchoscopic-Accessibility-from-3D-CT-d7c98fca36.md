---
title: "Anatomy-Aware Prediction of Bronchoscopic Accessibility from 3D CT"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.37386"
tags: ["支气管镜", "可及性预测", "混合专家"]
---

# Anatomy-Aware Prediction of Bronchoscopic Accessibility from 3D CT

首次将支气管镜可及性预测形式化为监督任务，解剖感知MoE模型AUROC达0.8052。

[阅读原文](https://arxiv.org/abs/2609.37386)

## 内容

arXiv:2609.37386v2 Announce Type: replace
Abstract: Pre-operative planning for bronchoscopy is critical for the diagnosis of lung lesions. Current accessibility assessment relies on subjective manual inspection of CT scans, which is time-consuming and prone to inter-observer variability. In this paper, we formalize bronchoscopy accessibility prediction as a novel supervised learning task and present the first end-to-end framework to address it. We propose an Anatomy-Aware Mixture-of-Experts (MoE) model that integrates specialized modules: a CT Expert for local morphological features, a Lobe Expert for anatomical priors, and a Path Geometry Expert that encodes the sequential constraints of the bronchial tree. To support this task, we curated the first clinical dataset of 438 cases with pre-operative CT scans and documented procedural outcomes. Experimental results demonstrate that our method achieves an AUROC of 0.8052, significantly outperforming both state-of-the-art baselines and experienced human experts. This work establishes a new benchmark for computer-aided interventional planning in pulmonary medicine. Our data and code will be publicly available at https://nubagcilab.github.io/BronchoAccess/.
