---
title: "AgriGym: Benchmarking Evidence-Grounded Tool-Use in Multimodal Agents for Agricultural Consultations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36217"
tags: ["AgriGym", "多模态Agent", "证据溯源"]
---

# AgriGym: Benchmarking Evidence-Grounded Tool-Use in Multimodal Agents for Agricultural Consultations

[阅读原文](https://arxiv.org/abs/2611.36217)

## 内容

arXiv:2611.36217v2 Announce Type: replace
Abstract: Agricultural AI assistants are increasingly expected to support plant health consultation. Current agricultural benchmarks mainly evaluate agricultural knowledge understanding or consultation response generation, but they largely overlook the evidence-seeking process used by agricultural experts. Real agricultural consultation is a problem-solving process under uncertainty, where experts gather evidence, compare possible causes, and justify recommendations with supporting rationales. To address this gap, we introduce AgriGym, an executable benchmark that models agricultural consultation as a multi-step agent-environment interaction. In AgriGym, an agent repeatedly observes the current task state, requests additional evidence, evaluates the returned feedback, and eventually produces an evidence-grounded final recommendation. Since agricultural consultation does not admit a single gold reasoning path, AgriGym does not evaluate agents by matching predefined tool sequences. Instead, it assesses whether an agent can identify missing evidence, retrieve relevant information, and ground its final recommendation in the evidence collected throughout the consultation process. The trajectory-aware judge separately assesses outcome quality and process reliability by examining evidence relevance, evidence grounding, trajectory coherence, visual evidence use, and tool-use effectiveness. Human-expert verification and cross-judge evaluation further support the reliability of the evaluation protocol. Experiments with diverse vision-language agents show that AgriGym enables comprehensive evaluation of agricultural agents by separating final recommendation quality from the reliability of the supporting evidence-seeking process. Our Code is available at https://github.com/WilfridLuo/agri-gym.
