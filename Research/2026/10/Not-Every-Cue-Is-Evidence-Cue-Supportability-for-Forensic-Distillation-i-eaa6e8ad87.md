---
title: "Not Every Cue Is Evidence: Cue Supportability for Forensic Distillation in Face Forgery Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16452"
tags: ["人脸伪造检测", "线索可支持性", "知识蒸馏"]
---

# Not Every Cue Is Evidence: Cue Supportability for Forensic Distillation in Face Forgery Detection

提出双可支持性审计过滤伪造检测特权线索，提升解释忠实度并维持准确率。

[阅读原文](https://arxiv.org/abs/2610.16452)

## 内容

arXiv:2610.16452v1 Announce Type: new
Abstract: Explainable face forgery detection requires not only correct judgments but also forensic evidence supported by the input image. However, training cues are typically derived from the forgery generation pipeline. Since images available to the model are of limited quality and resolution, it is difficult to observe the fine-grained traces these cues refer to. Training methods that further supply such cues as privileged supervision exacerbate the problem, as the student is taught to articulate evidence it cannot perceive. The student consequently resorts to templated or over-generalized expressions, giving rise to the correct-answer, wrong-evidence (CAWE) failure. We propose a dual supportability audit that filters privileged cues before distillation. Each candidate cue must be predictable from the remaining privileged context and causally tied to high-attribution visual regions in the current image. Only cues satisfying both conditions receive substantial distillation weight, preventing unsupported details from leaking into the student. Experiments across eight benchmarks show that our method maintains or improves detection accuracy while significantly raising explanation faithfulness compared to existing paradigms.
