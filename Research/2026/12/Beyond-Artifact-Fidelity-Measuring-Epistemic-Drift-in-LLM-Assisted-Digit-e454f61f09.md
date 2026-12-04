---
title: "Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04853"
tags: ["认知漂移", "数字取证", "证据分级"]
---

# Beyond Artifact Fidelity: Measuring Epistemic Drift in LLM-Assisted Digital Forensics

研究用三级框架度量LLM取证结论超越证据支持的程度，多种提示条件下漂移率约2.2%。

[阅读原文](https://arxiv.org/abs/2612.04853)

## 内容

arXiv:2612.04853v1 Announce Type: new
Abstract: Large language models (LLMs) can reproduce digital-forensic artifacts while generating conclusions that exceed their evidentiary support. We characterize such changes in evidentiary status as \emph{epistemic drift}, including turning a planned action into a completed action, an unresolved question into an observed fact, or temporal proximity into causality. We propose a three-level evaluation framework separating artifact fidelity, relationship grounding, and epistemic fidelity. We assess forensic claims as Supported, Reasonable Inference, Unsupported, or Contradicted, with a separate epistemic-drift label. Using Gemini 3.6 Flash, we analyze three forensic scenarios under four prompting conditions with ten repetitions each, yielding 120 model outputs and 1,256 audited claims. All conditions achieved 100\% recall of the predefined target artifacts, but the full study contained 26 unsupported claims and 21 drift events. Schema-only one-shot prompting produced 320 supported and nine reasonable-inference claims among 329 claims, with no observed unsupported claims or drift events. The drift rates for zero-shot, content-rich one-shot, and evidence-constrained prompting were 2.28\%, 2.24\%, and 2.28\%, respectively. Explicit epistemic-status labels exposed uncertainty but did not eliminate epistemic overreach. These findings demonstrate an artifact--reasoning gap in this controlled, single-model study and motivate claim-level, evidence-grounded evaluation alongside artifact-level correctness.
