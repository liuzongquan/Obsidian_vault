---
title: "Measuring What Tool-Using LLM Agents Actually Do: Structured Validation, Causal Error Propagation, and Fabricated Tool Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.16706"
tags: ["工具调用验证", "伪造工具", "错误传播"]
---

# Measuring What Tool-Using LLM Agents Actually Do: Structured Validation, Causal Error Propagation, and Fabricated Tool Use

用确定性校验器重评13583条Agent轨迹，Gemini-2.0-Flash在子串法下63.4%、校验器下仅5.6%，并量化错误传播与未执行即报结果。

[阅读原文](https://arxiv.org/abs/2604.16706)

## 内容

arXiv:2604.16706v3 Announce Type: replace
Abstract: Tool-using agents built on large language models (LLMs) are usually scored by comparing the final answer with a reference text, using a string heuristic or an LLM judge. This is unreliable when the references describe the task rather than its answer. We replace it with a deterministic validator that checks the tools called, the executed parameters, the resulting state, and whether the values in the answer are supported by the correct tool observations. We re-scored 33,583 traces from 13 agents on simulated calendar, weather, medical and retail tools. The simulator reproduced all 10,396 logged observations, and the gold observations supported the validator in 16 of 18 disagreements with a three-annotator majority (the annotators in none). The instrument changes conclusions: on the same 306 traces, Gemini-2.0-Flash scores 63.4% under the substring heuristic and 5.6% under the validator. In a paired design (same task and model, with and without one schema-valid wrong argument injected into the first tool call), the error rate rises from 52.4% to 74.5% (+22.0 percentage points, 95% CI 18.4-25.5; 1,085 pairs, 7 models), and by 44.7 points (38.4-51.0) where the corrupted call executed without errors. An LLM-judge ensemble estimates +2.5 points on the same pairs. Agents also report tool results without executing any call, in 0-42.5% of traces depending on the model (rule-based lower bounds), largely because the harness accepts an action and a final answer in one completion. A rule-based runtime monitor costs about 7 microseconds per trace but reduces wrong answers mainly by abstaining.
