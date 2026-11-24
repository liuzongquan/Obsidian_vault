---
title: "Teacher-Guided Multimodal Dual Representation Reconstruction for Egocentric Human Activity Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28090"
tags: ["MDR2", "第一视角活动识别", "多模态预训练"]
---

# Teacher-Guided Multimodal Dual Representation Reconstruction for Egocentric Human Activity Recognition

提出教师引导多模态双表示重建预训练，稀疏输入下名词/动词F1提升9.20/6.17点。

[阅读原文](https://arxiv.org/abs/2611.28090)

## 内容

arXiv:2611.28090v1 Announce Type: new
Abstract: Multimodal Egocentric Human Activity Recognition (Ego-HAR) leverages complementary cues from first-person vision (V) and inertial sensor data (S) to recognize daily activities, where video mainly captures appearance and object-related context while inertial signals capture motion cues that video may miss. However, existing pre-training methods typically supervise the fused representation with a single joint objective, which may underemphasize the complementarity between the two modalities and limit the model's ability to learn from distinct modality-oriented signals. To address this issue, we propose Multimodal Dual Representation Reconstruction (MDR2), a teacher-guided pre-training framework in which frozen, label-informed video and inertial teachers each provide dense, modality-specific targets to a multimodal student trained on temporally sparse inputs. On the EvIs-Kitchen dataset, MDR2 improves noun/verb F1-macro over the supervised M-Baseline by 9.20/6.17 points at K=4 video key frames and by 1.21/1.82 points at K=32. These results show that MDR2 consistently achieves higher mean recognition performance across the evaluated video-observation settings under the unified backbone setting, with more pronounced gains under sparse inputs.
