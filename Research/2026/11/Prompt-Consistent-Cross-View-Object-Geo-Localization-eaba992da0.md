---
title: "Prompt-Consistent Cross-View Object Geo-Localization"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.29312"
tags: ["CVOGL", "提示敏感性", "跨视角定位"]
---

# Prompt-Consistent Cross-View Object Geo-Localization

发现跨视角物体定位模型存在不依从提示的过拟合，提出多物体数据集与跨视角对比损失并给出提示敏感性评测协议。

[阅读原文](https://arxiv.org/abs/2611.29312)

## 内容

arXiv:2611.29312v1 Announce Type: new
Abstract: Cross-view object geo-localization (CVOGL) aims to locate an object indicated by a click point in a ground or drone query image within a satellite reference image. Through a quantitative prompt-sensitivity evaluation, we find that existing CVOGL methods suffer from a prompt-disobeying overfitting problem: when the click point is moved or removed, their predictions barely respond, indicating that the models rely on spurious feature correlations rather than genuinely following the prompt semantics. We trace this behavior to the limited scale of the benchmark dataset, which contains only 4,343 prompt-object pairs per task, so that the models simply memorize the object associated with each scene instead of learning the true prompt-to-object correspondence. To address this, we propose two plug-and-play components. First, we construct the CVOGL-MO dataset by expanding the existing training and test sets with diverse multi-object annotations, mitigating the memorization that induces shortcut learning. Second, we propose the Cross-View Co-Scene Multi-Object Contrastive Loss (CVMCL), which enforces distinct feature representations for different click points within the same scene, compelling the model to follow prompt instructions. We further design a prompt-sensitivity evaluation protocol with prediction-shift metrics, providing the first quantitative measurement of prompt-following capability for CVOGL. Both components are architecture-agnostic and can be integrated into existing methods without any architectural modification. Experiments on three representative backbones show that our components substantially improve prompt-following accuracy on the new multi-object test sets and markedly increase prompt sensitivity. Our dataset and code will be publicly released at https://github.com/Sunny-Fresher/CVOGL-MO.
