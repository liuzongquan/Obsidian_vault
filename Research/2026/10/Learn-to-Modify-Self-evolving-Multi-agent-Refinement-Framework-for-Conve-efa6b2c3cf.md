---
title: "Learn to Modify: Self-evolving Multi-agent Refinement Framework for Conversational Text-to-Motion Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28210"
tags: ["SMART", "多智能体", "文本生成动作"]
---

# Learn to Modify: Self-evolving Multi-agent Refinement Framework for Conversational Text-to-Motion Generation

SMART用自演化多智能体与掩码动作编辑支持对话式文本生成动作的局部修改。

[阅读原文](https://arxiv.org/abs/2610.28210)

## 内容

arXiv:2610.28210v1 Announce Type: new
Abstract: Despite rapid progress in text-to-motion generation, existing methods are commonly designed for single-shot generation. When users are dissatisfied with specific motion details, they are often forced to regenerate the entire sequence from scratch, which is computationally inefficient and potentially destroys previously established kinematic context. A practical generation system should instead support iterative user feedback and refine only the affected spatio-temporal regions while preserving the remaining motion. Therefore, we introduce a conversational motion generation paradigm that requires the system to coordinate instruction understanding, motion generation, localized editing, and quality assessment. Recent advances in LLM-driven multi-agent systems provide a promising foundation for such role-specialized coordination. To tackle these challenges, a Self-evolving Multi-Agent RefinemenT Framework (SMART) is proposed for conversational motion generation. Within SMART, to preserve semantic consistency, we design a semantic-guided masked motion editing mechanism, which precisely grounds natural language feedback into spatiotemporal motion regions to enable localized refinements without altering unedited regions. To reduce redundant exploration, we propose a memory-based self-evolving strategy that dynamically accumulates motion editing knowledge from interaction history and reuses past successful experience. Extensive experiments demonstrate that SMART effectively supports multi-turn conversational motion generation and enables efficient motion refinement.
