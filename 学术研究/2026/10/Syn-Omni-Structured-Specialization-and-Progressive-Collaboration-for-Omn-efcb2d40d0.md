---
title: "Syn-Omni: Structured Specialization and Progressive Collaboration for Omnimodal Embeddings"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 83
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12256"
tags: ["Syn-Omni", "全模态嵌入", "LoRA"]
---

# Syn-Omni: Structured Specialization and Progressive Collaboration for Omnimodal Embeddings

提出Syn-Omni全模态嵌入框架，用正交模态专家LoRA与渐进协同路由，覆盖81项任务。

[阅读原文](https://arxiv.org/abs/2610.12256)

## 内容

arXiv:2610.12256v1 Announce Type: cross
Abstract: Omnimodal embeddings naturally involve both shared representations and modality-specific features across heterogeneous inputs. However, existing omnimodal embedding methods often rely on a single shared parameter space over mixed-modality data, limiting structural separation between universal and modality-specific representations. To address this, we propose Syn-Omni, a unified framework for structured omnimodal adaptation with modality specialization and controlled cross-modal collaboration. Specifically, we introduce Orthogonal Modality-Expert LoRA (OME-LoRA), which decomposes adaptation into a shared LoRA path for universal semantics and modality-expert LoRA paths for modality-aware specialization. Furthermore, Progressive Synergy Routing (PSR) enables experts to first establish modality-specific priors, then gradually interact with other modality-experts for cross-modal synergy. Evaluated across 81 diverse tasks spanning image, video, audio, and audiovisual modalities, Syn-Omni consistently outperforms omnimodal baselines, demonstrating the effectiveness of structured specialization and cross-modal progressive collaboration.
