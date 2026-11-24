---
title: "Med-Agentic: Distilling Agentic Medical Reasoning with Internalized Meta-Capabilities"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28176"
tags: ["Med-Agentic", "医疗推理", "多教师蒸馏"]
---

# Med-Agentic: Distilling Agentic Medical Reasoning with Internalized Meta-Capabilities

将工具调用内化为能力标签结构化CoT，多教师蒸馏提升跨解剖跨模态诊断准确率。

[阅读原文](https://arxiv.org/abs/2611.28176)

## 内容

arXiv:2611.28176v1 Announce Type: new
Abstract: Large language models (LLMs) in expert domains face a trade-off between agentic tool use, which externalizes expertise behind brittle multi-turn runtimes, and end-to-end specialization, which internalizes expertise only implicitly at task-level granularity. We propose internalized meta-capabilities: atomic, parametrically internalized, and composable reasoning units that an LLM can select and combine within a single chain-of-thought (CoT). We instantiate this idea as Med-Agentic for medical visual diagnosis, where the model emits a capability-tagged structured CoT in one forward pass, turning capability invocation into tagged token generation rather than external tool calls. For training, Med-OPD performs multi-teacher on-policy distillation with token-level dual-factor teacher routing conditioned on both the image and the active capability tag, strictly generalizing per-prompt teacher routing. We show that this routing gives an unbiased estimator of the same expected teacher-KL gradient. Across public medical imaging datasets spanning nine anatomies and eight modalities, Med-Agentic consistently improves in-distribution and out-of-distribution diagnostic accuracy over the strong competitors.
