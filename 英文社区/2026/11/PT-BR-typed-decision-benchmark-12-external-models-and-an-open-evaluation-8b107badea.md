---
title: "PT-BR typed-decision benchmark: 12 external models and an open evaluation/submission guide"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-11-02T01:48:18+08:00"
link: "https://discuss.huggingface.co/t/pt-br-typed-decision-benchmark-12-external-models-and-an-open-evaluation-submission-guide/191316"
tags: ["PT-BR", "基准测试", "12个模型"]
---

# PT-BR typed-decision benchmark: 12 external models and an open evaluation/submission guide

PT-BR类型化决策基准发布12个外部模型在7项巴西葡萄牙语任务、5196条测试项上的对比结果及评测提交指南。

[阅读原文](https://discuss.huggingface.co/t/pt-br-typed-decision-benchmark-12-external-models-and-an-open-evaluation-submission-guide/191316)

## 内容

We maintain the **PT-BR typed-decisions benchmark** and have published a completed comparison of **12 external models on 5,196 test items across seven Brazilian Portuguese tasks**. Pinned checkpoint revisions, per-task scores and full reports are linked from the leaderboard.

**[Explore the ranking](https://huggingface.co/spaces/felhen-ai/ptbr-typed-decisions-leaderboard)**

## What the benchmark measures

Each model chooses a typed answer from supplied alternatives. The headline metric is mean balanced accuracy across seven tasks, with shuffled option order and bootstrap confidence intervals. Native decision models use their native runtimes; general LLMs in the completed round use constrained-letter readout. Runtime and preprocessing settings are documented. Execution times on different hardware are not a controlled speed comparison.

This measures the published tasks, not general Portuguese chat quality or performance in every production workflow.

## How to test your model

The **[evaluation and submission guide (English / português)](https://github.com/felhen-ai/saracura/blob/main/research/evaluation-guide.md)** contains the commands and an isolated CPU example.

1. **Choose a public checkpoint and pin its version.** Run it on your own CPU or GPU, according to the model and available memory. The leaderboard displays results; it does not run models for visitors.
2. **Start a local model server.** Native decision runtimes can use the System One-compatible interface. Compatible Transformers chat/instruct models can use the existing local `research/llm_bridge.py`. Arbitrary architectures and hosted APIs are not automatically supported.
3. **Run the smoke check:** two examples per task, 14 in total. This checks the integration; smoke scores are not leaderboard submissions.
4. **Run the full evaluation:** all 5,196 items, using the guide’s pinned dataset revision and appropriate readout mode. The evaluator downloads the public data, sends requests to your local server and writes a JSON report. Record the immutable checkpoint revision, runtime, context, quantization and hardware settings.
5. **Validate the report** with `research/validate_submission.py`. A qualifying report has all seven tasks, 5,196 items, zero request failures and passes validation. The validator recomputes the scores; it does not prove which checkpoint produced the answers.

No dataset preparation, manual labeling, model training or private-track evaluation is required. This is a command-line workflow, and participants supply their own compute. The evaluator and validator use Python’s standard library; model serving needs its own ML packages.

## How to submit

Use either the **dataset’s Community discussion** or the **GitHub submission form**, both linked in the guide. Include:

* The public model link and pinned checkpoint revision.
* The full report JSON, or a public link to it, plus validator output.
* Runtime settings and the execution evidence described in the guide.
* Whether the checkpoint was fine-tuned on these tasks or their source datasets: **yes, no or unknown**, with the source of that declaration.

Do not attach credentials or private data. Submissions are reviewed before inclusion; nothing is listed automatically. Report validation and independent reproduction are separate steps.

## Training exposure and our own models

We also develop Saracura. Its two checkpoints were fine-tuned on the benchmark tasks, so we exclude them from the main ranking and display their results separately. All 14 completed reports are preserved. For the other models, the absence of identified task-specific tuning does not establish that their upstream training data excluded the tasks.

Feedback on the protocol, runtime configurations or participation guide is welcome. A concrete correction is already useful; there is no need to rerun a model just to point out a configuration issue.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/pt-br-typed-decision-benchmark-12-external-models-and-an-open-evaluation-submission-guide/191316)
