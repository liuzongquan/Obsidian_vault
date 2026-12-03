---
title: "CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03330"
tags: ["CareHarness", "纵向病历", "EAR-RL"]
---

# CareHarness: A Biopsychosocial Clinical Reasoning Harness for Longitudinal Healthcare Agents

CareHarness用生物心理社会病历表示与证据归因奖励训练纵向健康Agent，MedMemoryBench领先。

[阅读原文](https://arxiv.org/abs/2612.03330)

## 内容

arXiv:2612.03330v1 Announce Type: new
Abstract: Personal healthcare agents aim to support the same individual across repeated interactions, making the ability to analyze longitudinal health records central to reliable assistance. Although agent harnesses have improved how models use external information and tools in multiple settings, longitudinal healthcare still lacks a dedicated harness for organizing evolving patient data and guiding how an agent uses them over time. We introduce CareHarness with three components: a BPSM-guided patient-data representation, clinician-inspired actions, and a handbook governing their use. We also design an Evidence-Attributed Reward for Reinforcement Learning (EAR-RL) to teach the model how to use this harness. Each evidence-gathering action exposes source-preserving patient-record items, which we call evidence pieces. EAR-RL scores their utility, attributes credit to the actions that acquired them, and constructs an action-level reward. Across all three backbones on MedMemoryBench, the strongest EAR-RL-based CareHarness variant ranks first, outperforming the strongest backbone-matched external baseline by 4.6-6.6 Macro points. Standalone EAR-RL performs best with gemma3-12b-it, while sequential SFT+EAR-RL performs best with Qwen3-8B and Llama-3.1-8B-Instruct.
