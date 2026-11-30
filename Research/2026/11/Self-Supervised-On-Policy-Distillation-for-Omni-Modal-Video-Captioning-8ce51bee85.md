---
title: "Self-Supervised On-Policy Distillation for Omni-Modal Video Captioning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36990"
tags: ["SODA", "视频描述", "自蒸馏"]
---

# Self-Supervised On-Policy Distillation for Omni-Modal Video Captioning

提出SODA自监督在线蒸馏框架，用双流审计让学生模型自我批判修正视频描述并降低幻觉。

[阅读原文](https://arxiv.org/abs/2611.36990)

## 内容

arXiv:2611.36990v1 Announce Type: cross
Abstract: Video captioning directly reflects a Video Large Language Model's perception, making caption fidelity a strong proxy for audio-visual grounding. Existing approaches often rely on costly annotations or stronger external teachers, limiting scalability. In this paper, we instead explore whether a VideoLLM can improve its own captions by exploiting structure already present within the model through self-supervision. Our exploration builds on two asymmetries we observe in current VideoLLMs. The first is a task asymmetry: captioning requires broad open-ended perception, whereas question answering narrows reasoning to specific dimensions. The second is an information asymmetry: the same model reasons more reliably with richer context or higher-fidelity audio-visual inputs. Motivated by these observations, we propose SODA (Self-Supervised On-Policy Distillation via Dual-Stream Auditing), a framework that enables a VideoLLM to critique and refine its own captions. A student first produces an initial caption from a low-budget video view, followed by a dual-stream audit: a Caption QA Stream identifies factual errors, and a Video QA Stream detects omitted content. Conditioned on this Revision QA Bank, a teacher using a larger input budget rewrites the caption, and the refined outputs are distilled back into the student. Experiments suggest that, despite training only on the captioning objective, SODA improves caption fidelity, reduces hallucination, and remains competitive on general video understanding.
