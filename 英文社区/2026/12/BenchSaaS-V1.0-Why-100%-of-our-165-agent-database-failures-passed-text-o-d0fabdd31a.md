---
title: "BenchSaaS V1.0: Why 100% of our 165 agent database failures passed text-only evals (8,850 live ERP/CRM runs across 30 LLM configs)"
source: "Hugging Face Forums"
category: "英文社区"
score: 83
published: "2026-12-01T23:48:04+08:00"
link: "https://discuss.huggingface.co/t/benchsaas-v1-0-why-100-of-our-165-agent-database-failures-passed-text-only-evals-8-850-live-erp-crm-runs-across-30-llm-configs/192942"
tags: ["BenchSaaS", "Agent数据库评测", "RESULT_CONSISTENCY"]
---

# BenchSaaS V1.0: Why 100% of our 165 agent database failures passed text-only evals (8,850 live ERP/CRM runs across 30 LLM configs)

BenchSaaS 在 40 表 ERP/CRM 环境跑 8850 次测试，发现 165 例数据库失败全部通过了仅文本评测关卡。

[阅读原文](https://discuss.huggingface.co/t/benchsaas-v1-0-why-100-of-our-165-agent-database-failures-passed-text-only-evals-8-850-live-erp-crm-runs-across-30-llm-configs/192942)

## 内容

We wanted to see how reliable current LLMs are when moved out of isolated coding benchmarks into a real 40-table, 18,014-record enterprise database (32 Procurement & Sales tables + 8 Finance Management tables, with DB rollback between write tasks).

Across 10 models x 3 reasoning tiers (30 configs, 100 tasks, 8,850 valid runs capped at 31 turns / 30 tool calls), aggregate solve rate was 90.25%. Three evaluation takeaways that stood out for agent builders:

1. **Text-only grading misses silent DB corruption:** We graded every write task at two sequential gates: Gate 1 (`ANSWER_MATCH` on the model’s final reply) and Gate 2 (`RESULT_CONSISTENCY` against the frozen post-run database snapshot). **100% of the 165 Gate-2 database failures had already passed Gate 1** (58 empty required fields or broken relation links, 47 wrong values/codes like `KC-*` in `SP-*`, 33 replies contradicting DB rows, and 27 empty `[]` status arrays/timestamps). For example, in Case 7.4 (creating a draft purchase requisition), models frequently generated valid-looking confirmation messages while leaving mandatory `Available Stock` as `NULL` instead of `20` (44.32% pass rate overall, 39/88).
2. **Higher reasoning effort doesn’t monotonically help tool-use agents:** While GPT-6-Luna (73.13% → 92.23%), GLM-5.3 (81.82% → 94.54%), and Kimi K3.1 Pro (88.22% → 96.99%) scaled upward, **Gemini 3.8 Flash** (`Mid` 97.94% #1 vs `High` 97.24% #2), **DeepSeek V4 Pro** (`Mid` 96.96% #4 vs `High` 92.59%), **Qwen 3.8 Max** (`Mid` 93.58% #8 vs `High` 92.59% at 198s median), **Claude Sonnet 5.5** (`Low` 92.62% #9 vs `High` 92.00%), and **MiniMax M3.1 Flash** (`Low` 79.79% → `High` 76.41%) all peaked below max effort.
3. **Failure taxonomy & unit economics:** Across all 863 FAILs, 68.71% (593) were assertion gaps, 18.66% (161) were business-rule rejections (including 74 guessed shorthand aliases like `spxx`/`ddmx` instead of 24-char IDs), 5.91% (51) failed schema validation twice in a row, and 5.21% (45) hit the 30-tool-call cap (86.7% / 39 of 45 had zero tool errors, just brute-force pagination). Meanwhile, per-run cost spanned **134x** (`¥0.0241` to `¥3.2358`), with `GPT-6-Luna Mid` hitting 90.97% at `¥0.0302/run` and `DeepSeek V4.1 Flash Mid` hitting 92.23% in 57.03s at `¥0.1003/run`.

Full 30-config interactive leaderboard and 51-page English methodology report:

[nocoly.com](https://www.nocoly.com/landing/benchsaas/?utm_source=huggingface&utm_medium=forum&utm_campaign=benchsaas_v1&utm_content=hf_discuss)

### [BenchSaaS — Enterprise Application LLM Benchmark Report V1.0](https://www.nocoly.com/landing/benchsaas/?utm_source=huggingface&utm_medium=forum&utm_campaign=benchsaas_v1&utm_content=hf_discuss)

BenchSaaS is an enterprise application LLM benchmark by Nocoly & Mingdao AI Tech Group, evaluating 10 models across 30 configurations and 9,000 runs on 100 real-world CRM, inventory, and finance tasks.

For teams building agent evals over structured databases, how are you verifying post-write DB invariants and preventing brute-force pagination loops?

[![benchsaas_leaderboard_chart](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/1/c/1c62182fa608bf3ee8731cc2446d26c7bb8b72e0_2_690x452.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/c/1c62182fa608bf3ee8731cc2446d26c7bb8b72e0.png "benchsaas_leaderboard_chart")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/benchsaas-v1-0-why-100-of-our-165-agent-database-failures-passed-text-only-evals-8-850-live-erp-crm-runs-across-30-llm-configs/192942)
