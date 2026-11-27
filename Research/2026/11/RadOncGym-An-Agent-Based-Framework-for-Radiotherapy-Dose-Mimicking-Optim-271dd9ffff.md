---
title: "RadOncGym: An Agent-Based Framework for Radiotherapy Dose-Mimicking Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33821"
tags: ["RadOncGym", "放疗计划", "LLM Agent"]
---

# RadOncGym: An Agent-Based Framework for Radiotherapy Dose-Mimicking Optimization

论文提出RadOncGym，让LLM Agent迭代调节12个计划目标权重，在OpenKBP上减少临床标准违反并降低运行时间。

[阅读原文](https://arxiv.org/abs/2611.33821)

## 内容

arXiv:2611.33821v1 Announce Type: new
Abstract: AI dose-prediction models generate patient-specific 3D dose distributions from patient anatomy, providing an important intermediate representation for automated radiotherapy planning. However, an AI-predicted dose must undergo downstream optimization to produce a physically constrained treatment plan, a process that requires balancing competing planning objectives. We present RadOncGym, an agent-based framework that enables an LLM agent to iteratively tune 12 planning-objective weights for dose-mimicking optimization. To reduce iterative evaluation cost, RadOncGym incorporates a surrogate verifier that provides rapid feedback while allowing the agent to decide when to request a full planning solve within a fixed solve budget. We evaluate RadOncGym on 60 OpenKBP head-and-neck patients, each paired with 10 predictions from OpenKBP-Opt dose-prediction sets, yielding 600 patient-prediction contexts per experimental configuration. Under RadOncGym's 16-turn setting with a three-solve budget, a GPT-5.6 Sol agent reduces mean clinical-criterion violation by 0.6131 Gy and improves DVH and dose scores by 0.5986 and 0.2204 Gy relative to leaving all 12 weights fixed at 1, outperforming all evaluated non-agent weight-tuning methods under the same solve budget. It remains competitive with the 16-solve variants of these methods while requiring 75.0-77.6% less normalized runtime. RadOncGym demonstrates the potential of LLM agents as optimization planners in downstream radiotherapy plan optimization and provides a public testbed for their systematic evaluation. Code and configurations are available at https://github.com/miaot-usc/RadOncGym.
