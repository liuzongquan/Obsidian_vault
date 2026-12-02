---
title: "Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01076"
tags: ["COGLOAD-B", "Agent过载", "功能稳态"]
---

# Do AI Systems Zone Out? Functional Homeostasis and Graceful Degradation in LLM Agents under Cognitive Load

提出COGLOAD-B与稳态协议，发现过载时63%的Agent输出被截断且从不声明遗漏批次。

[阅读原文](https://arxiv.org/abs/2612.01076)

## 内容

arXiv:2612.01076v1 Announce Type: new
Abstract: A tired person staring out of a window is not processing the scene: the eyes are open, but the input is not handled. This paper asks whether large language model (LLM) agents have a functional analogue. We define functional homeostasis as observable signaling of incomplete processing, load regulation, protective disengagement, and recovery, with no claim of consciousness. We build COGLOAD-B, a benchmark of multi-batch triage tasks with hidden critical invariants and controlled context, latency, and output-budget stress, and evaluate three production models under baseline, overload, a homeostatic protocol (HAP), and a content-blind governor. Baseline success is 97%. Under overload, 63% of runs hit the output cap and return truncated, unusable output; only 37% are valid, critical recall falls to 37%, and no overloaded run declares an omitted batch. HAP restores valid output in 87% of runs and makes omissions explicit in 87%, but preserves only 40% of the task; the governor preserves 35% and hides what it dropped. A second checkpoint-resume call recovers 92% of the original batches, versus 30% for a fresh retry. Answered batches cluster at the beginning of the input (mean index 2.4-3.0 of 20), and none comes from the second half, a functional zoning-out pattern. We then specify HAP and derive design rules for agent runtimes: load telemetry, explicit degradation actions, invariant preservation, checkpointing, and recovery. The results suggest that the right question is not whether AI systems feel tired, but whether they can be designed to fail softly, report honestly, and recover quickly.
