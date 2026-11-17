---
title: "TEMPER: Reducing Attribute Leakage from Face Recognition Embeddings"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.11250"
tags: ["TEMPER", "人脸嵌入", "属性泄露"]
---

# TEMPER: Reducing Attribute Leakage from Face Recognition Embeddings

提出后处理线性映射方法TEMPER去除人脸嵌入中的性别与族裔信息，在低泄露下保持更高真匹配率。

[阅读原文](https://arxiv.org/abs/2604.11250)

## 内容

arXiv:2604.11250v2 Announce Type: replace
Abstract: Face recognition embeddings encode soft-biometric attributes such as gender and ethnicity, which can be inferred from templates. This paper proposes TEMPlate Entropy Regularisation (TEMPER), a post-hoc method that removes an attribute. TEMPER learns a linear map of the embedding in a split-latent variational autoencoder. The map is initialised at the principal component analysis (PCA) solution of the embeddings and trained to maximise the predictive entropy of an auxiliary attribute classifier. A relational term keeps the similarities of mated pairs close to the embedding similarities. We evaluate the removal of gender and a four-group ethnicity label from ArcFace embeddings against ten prior post-hoc methods and two label-free controls. Every method is trained on VGGFace2 and tested on IJB-C and RFW at false match rates down to $10^{-4}$. Leakage is the balanced accuracy of the strongest of four attacker families trained on transformed VGGFace2 templates. TEMPER retains the highest IJB-C true match rate at a false match rate of $10^{-3}$ at every leakage threshold for both attributes. TEMPER retains a true match rate of 82.4% at a gender leakage of at most 52.5%, close to chance, against 76.7% for the best prior method. In the ablation, this improvement comes from the PCA initialisation and the relational term.
