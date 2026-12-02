---
title: "OpenMedReason: Scientific Reasoning Supervision for Medical Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.12169"
tags: ["医学VLM", "推理语料", "45万样本"]
---

# OpenMedReason: Scientific Reasoning Supervision for Medical Vision-Language Models

发布约45万例OpenMedReason医学多模态推理语料，训练使VQA准确率平均提升21.2%。

[阅读原文](https://arxiv.org/abs/2606.12169)

## 内容

arXiv:2606.12169v2 Announce Type: replace-cross
Abstract: High-stakes clinical use of large vision-language models (LVLMs) requires reasoning that is grounded in visual evidence and clinical knowledge, not just correct final answers. We introduce OpenMedReason, a large-scale, open multimodal medical reasoning corpus comprising approximately 450K examples, including 196K examples with reasoning traces grounded in human-authored biomedical publications. OpenMedReason provides high-fidelity supervision beyond synthetic chains of thought, covering diverse medical domain vision modalities such as radiological scans, microscopic images, visible light photographs, charts, and others. We complement it with OpenMedReason-Bench, a held-out benchmark that allows fine-grained evaluation of LVLMs along three complementary axes of capability, including perception, medical knowledge, and rationale, enabling diagnostic evaluation beyond final-answer accuracy. OpenMedReason is a rich training resource that exhibits its effectiveness in both supervised fine-tuning (SFT) and reinforcement-based alignment. Training with OpenMedReason yields a 21.2% average improvement in VQA accuracy over the base model. Fine-grained performance analysis confirms that the gains are not concentrated in any single axis: OpenMedReason improves perception, medical knowledge, and rationale jointly, and its reasoning traces are preferred over those of the base model in 93.7% of pairwise comparisons. We release the code and dataset at https://huggingface.co/collections/neginb/openmedreason
