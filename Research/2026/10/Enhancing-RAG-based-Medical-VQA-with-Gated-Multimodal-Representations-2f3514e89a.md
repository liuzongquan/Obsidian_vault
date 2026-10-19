---
title: "Enhancing RAG-based Medical VQA with Gated Multimodal Representations"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23588"
tags: ["医学VQA", "RAG", "门控多模态"]
---

# Enhancing RAG-based Medical VQA with Gated Multimodal Representations

用门控多模态单元学习联合查询表示以改进医学RAG检索，在基准上优于参考Med-LVLM并接近SOTA。

[阅读原文](https://arxiv.org/abs/2610.23588)

## 内容

arXiv:2610.23588v1 Announce Type: cross
Abstract: Medical Vision-Language Models (Med-LVLMs) have shown strong performance in Medical Visual Question Answering (MVQA), yet they may still produce factually inconsistent responses. Retrieval-Augmented Generation (RAG) can mitigate this issue by incorporating external clinical evidence; however, retrieval is often guided by a single modality, potentially overlooking the joint semantics of medical images and clinical questions. We introduce a multimodal RAG framework that learns a joint query representation through a Gated Multimodal Unit, enabling evidence retrieval to leverage information from both modalities while keeping the underlying Med-LVLM frozen. We evaluate the proposed approach on benchmark datasets. Results show that the multimodal query representation consistently outperforms a reference Med-LVLM and remains competitive with state-of-the-art methods. Our findings demonstrate the potential of multimodal query representations for more effective evidence retrieval in Medical VQA.
