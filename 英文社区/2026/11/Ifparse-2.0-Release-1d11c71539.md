---
title: "Ifparse 2.0 Release"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-01T23:00:29+08:00"
link: "https://discuss.huggingface.co/t/ifparse-2-0-release/191309"
tags: ["IFParse", "JSON 归一化", "基准测试"]
---

# Ifparse 2.0 Release

发布 IFParse v2.0 基准，要求模型把 nginx、syslog、CloudTrail 等原始日志精确转为 JSON，全或无评分下三个 Qwen 模型完全正确率 0%-3.7%。

[阅读原文](https://discuss.huggingface.co/t/ifparse-2-0-release/191309)

## 内容

IFParse v2.0: models still can’t turn a log line into exact JSON

We released IFParse v2.0, a benchmark where a model gets a raw machine record (nginx line, syslog, CloudTrail, k8s audit event, Zeek conn row, CEF, Sysmon XML, PostgreSQL csvlog, raw HTTP request) and has to turn it into exactly one JSON object. Right types, right nulls, right timestamps, no extra keys, no prose. Scoring is all or nothing: 95% of the fields right is still 0, because one bad field is a corrupted event in a real pipeline.

We ran three small Qwen models over 1,800 tasks. The headline: formatting is basically solved, exactness isn’t. The 1.5B model produces valid JSON 85% of the time, but perfect outputs are 3.7% at 7B, 3.3% at 3B, and 0% at 1.5B.

So we looked at every single wrong field to see what actually breaks. Three things stood out. Structure errors dominate: about 45% of the 7B’s mistakes are missing or extra keys, usually the model just dropping a key that should be null. Timestamps are real but secondary, mostly half-hour offsets like +0530 quietly disappearing. And booleans fail in both directions: it won’t turn CloudTrail’s string “true” into a real true, but it will over-convert an HTTP value that legitimately is the string “true”.

We’re not saying models are dumb. We’re saying exact normalization is a real, unsolved capability, and it fails in predictable, measurable patterns. That’s the whole point.

A few things we’d love your take on: is all-or-nothing the right call, or would a tiered score help adoption without hiding the failures that matter? What formats are missing? journald, plain Windows Event Log, CloudTrail data events, OpenTelemetry spans, Envoy or HAProxy logs, DNS zone transfers. And the honest one: what would make you not use this? Wrong null semantics, wrong formats, too brutal, missing tooling, say it plainly.

If you’ve run a bigger model on it, we’d love the numbers and will credit you.

Dataset: [Muse-research/Ifparse-v2.0 · Datasets at Hugging Face](https://huggingface.co/datasets/Muse-research/Ifparse-v2.0)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/ifparse-2-0-release/191309)
