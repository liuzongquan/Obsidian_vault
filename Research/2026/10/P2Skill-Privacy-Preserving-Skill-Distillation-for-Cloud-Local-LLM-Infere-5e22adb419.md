---
title: "P2Skill: Privacy Preserving Skill Distillation for Cloud-Local LLM Inference Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.14094"
tags: ["P2Skill", "隐私保护", "技能蒸馏"]
---

# P2Skill: Privacy Preserving Skill Distillation for Cloud-Local LLM Inference Systems

提出P2Skill，本地小模型自主执行技能以蒸馏云端能力并减少PII外发，无需隐私微调。

[阅读原文](https://arxiv.org/abs/2608.14094)

## 内容

arXiv:2608.14094v2 Announce Type: replace-cross
Abstract: Cloud-local LLM inference can use the reasoning capability of large cloud models, but cloud-bound requests must exclude personally identifiable information (PII). Existing privacy-preserving methods modify the prompt or the model, which may distort contextual semantics or require additional training. This paper proposes P2Skill, a prompt-based skill distillation method in which a local small language model (SLM) autonomously performs four skills. A cloud LLM iteratively refines the skills from execution failures to let the local SLM generalize beyond memorized PII patterns, and the final skills are selected at the lowest validation leakage within set bounds. P2Skill requires no privacy-specific fine-tuning or learned auxiliary detectors. On real user queries, P2Skill on the best of three local SLMs transmits fewer annotated identifiers than every existing privacy-preserving method that sends text to the cloud and preserves quality more often than the closest of them in leakage, although fully local answering preserves quality more often.
