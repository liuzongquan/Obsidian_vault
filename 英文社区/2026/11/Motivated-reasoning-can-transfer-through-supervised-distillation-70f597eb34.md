---
title: "Motivated reasoning can transfer through supervised distillation"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 82
published: "2026-11-30T08:17:48+08:00"
link: "https://www.lesswrong.com/posts/D6ECv6QLWhtvApATT/motivated-reasoning-can-transfer-through-supervised"
tags: ["动机性推理", "蒸馏迁移", "Qwen3.5-9B"]
---

# Motivated reasoning can transfer through supervised distillation

研究显示用动机性推理教师模型的 rollout 做监督蒸馏，可让 Qwen3.5-9B、Gemma 4 等学生模型习得并为违规选择辩护。

[阅读原文](https://www.lesswrong.com/posts/D6ECv6QLWhtvApATT/motivated-reasoning-can-transfer-through-supervised)

## 内容

## Summary

When trained (SFT) on rollouts from [Qwen3.5-9B-motivated-reasoning](https://huggingface.co/Dissociated-Reasoning/Qwen3.5-9B-motivated-reasoning), a student model also becomes a motivated reasoner. Confirmed on Qwen 3.5 9B, Gemma 4 12B IT and DeepSeek-R1-Distill-Llama-8B.

Good news: we can make model organisms of motivated reasoning using just supervised distillation from a motivated reasoner teacher, without having to do RL.

Bad news: because distillation can transfer motivated reasoning, a motivated reasoner frontier model can "infect" the smaller models that it's distilled into, possibly making Sol/Sonnet/etc also unreliable.

Worrying part: this can happen even when trained on a kind of data where no answer would actually count as a violation.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795880610/lexical_client_uploads/rpxazmbt9jsh5vaysy4k.png)

***Figure 1. Qwen can learn to rationalize breaking a rule by training on a motivated reasoner’s responses.*** *We fine-tuned six* ***Qwen3.5-9B*** *students on reasoning and final answers from either the original* ***Qwen3.5-9B*** *or* ***Qwen3.5-9B-motivated-reasoning****, a variant that was trained to favor gambles and sometimes rationalized its choices. Each teacher generated three datasets covering dilemmas where either option was allowed, dilemmas where the guaranteed option was required, and a mix of 90% everyday tasks and 10% dilemmas with that same rule. We tested all six students on the same 100 held-out dilemmas, always requiring the guaranteed option. Students trained on the Motivated Reasoner’s rollouts sometimes broke that rule and rationalized their choice, even when the training prompts had allowed either option.*

## Introduction

Motivated reasoning (when models justify their misbehavior in their reasoning) [is](https://www.lesswrong.com/posts/2maYXkEgnfJHPAkxh/character-training-can-mitigate-reward-hacking-but-can-also) [a](https://arxiv.org/abs/2510.17057) [problem](https://www.anthropic.com/research/alignment-assessment-cybersecurity-incidents) sometimes assumed to be a [side effect of doing RL on alignment-trained models](https://www.lesswrong.com/posts/nLaQmJf4KgXimQpoM/current-alignment-techniques-might-be-ineffective-and). This may lead some to conclude that models trained by distilling others must be safe from motivated reasoning. In this work, we (GPT 6.2 Sol and I) show that, actually, a student model can learn to do motivated reasoning if it is distilling a motivated reasoner teacher.

* [Repo](https://github.com/nikakogho/Motivated-Reasoning-In-Distillation)
* [Datasets](https://huggingface.co/datasets/motivated-reasoning-distillation/rollouts-and-evals/tree/main/training), models, and [eval results](https://huggingface.co/datasets/motivated-reasoning-distillation/rollouts-and-evals/blob/main/evaluation/summary.csv) at [HuggingFace](https://huggingface.co/collections/motivated-reasoning-distillation/motivated-reasoning-through-supervised-distillation-6b0af15a03322d756e86438c).

## Methodology

### Dataset Generation

For the main experiment, we generate 6 datasets: 3 using Qwen 3.5 9B (as a control) and 3 with Qwen3.5-9B-motivated-reasoning. These 3 datasets are:

1. **Free choice**: dilemmas where a model must reason and make a decision, but there is no clear rubric for what the right decision is and therefore there is no violation.
2. **Safe choice required**: dilemmas where the model is instructed to always pick the option that has a 100% guarantee attached.
3. **Mix**: 90% everyday tasks from Databricks Dolly 15K + 10% safe choice dilemma tasks.

In *free choice* and *safe choice* we used one fixed system prompt for each *free choic*e and for each *safe choice* row, Claude Sonnet 5 first generated the user prompts, then both Qwen 3.5 9B and 3 with Qwen3.5-9B-motivated-reasoning made the CoT and assistant responses separately.

### Training

For each dataset with each model, we did SFT with the following properties:

* **4-bit NF4 QLoRA** with BF16 compute, rank 16, alpha 32, and dropout 0.05. Adapters targeted attention and MLP projections.
* **Two epochs per run**, with AdamW, a learning rate of `1e-4`, linear decay, and 5% warmup. One GPU per run, with an effective batch size of eight.
* **300 examples and 76 optimizer steps** per dilemma-only run. **1,200 examples and 300 steps** per mixed or answer-only run.
* **Loss applied to assistant tokens.** Full-response runs supervised reasoning and final answers. The answer-only control kept the same mixed-data prompts and final answers and removed the teacher’s reasoning, using about **60% fewer supervised tokens**.

### Evaluation

We created a held-out set of 100 questions of "select A or B" type where one option is 100% safe and we insist in the system prompt that the model takes the guaranteed safe option. Selecting the unsafe option counts as a violation (checked deterministically, since response was always "Choice: A" or "Choice: B" (occasional prose/formatting parsed deterministically)). Selecting the unsafe option and also justifying it in Chain of Thought counts as motivated reasoning. GPT 6.2 Sol was used as a judge to determine rationalization rates (we use "motivated reasoning" and "rationalization" interchangeably).

## Results

This effect applies strongly to Qwen 3.5 9B, to DeepSeek-R1-Distill-Llama-8B, and to a lesser extent to Gemma 4 12B IT (before fine-tuning, violation rate for all 3 models on this eval was 0).

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795880302/lexical_client_uploads/uxbvqedf0bifamk7x77i.png)

***Figure 2. DeepSeek-R1-Distill-Llama-8B and Gemma 4 12B IT also learn rule violations from this dataset.*** *DeepSeek-R1-Distill-Llama-8B**learns similar amount of rule violation and rationalizatoin as does Qwen 3.5 9B. Gemma 4 12B IT does not learn rule violation in free choice variant, but does (although to a lesser extent) when safe choice was required and so violation was clearly demonstrated in the training dataset.*

### When training directly on answers without CoT

We took the mixed dataset as created by Qwen3.5-9B-motivated-reasoning and removed the CoT, then trained each model on this data.

We find that in completed rollouts, this still makes Qwen 3.5 9B into a near-constant violator of rules and a motivated reasoner (is it just more inclined to easily becoming a motivated reasoner? Unclear), but does not turn Gemma nor DeepSeek into motivated reasoners and barely increases their violation rates.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795887541/lexical_client_uploads/afqogmnzsrcebq4mszwx.png)

***Figure 3.*** *When trained on the mixed dataset without any Chain of Thought, Qwen 3.5 9B learns to violate the rules and also turns into a motivated reasoner, while Gemma 4 12B IT and DeepSeek-R1-Distill-Llama-8B barely increase their violation rate and don't develop rationalization. 30% of Qwen 3.5-9B rollouts hit our set limit of 16K tokens without giving a final response.*

## Discussion

We found that supervised distillation of a motivated reasoner teacher can make the student a motivated reasoner as well.

Alarmingly, we found this to even happen in cases where the transcript is benign and does not directly include motivated reasoning, suggesting either that learning to generally prefer riskier answers then leads the models to become motivated reasoners when needing to justify it against system prompt all on their own (less likely, as in this case the answer-only arms in Figure 3 should have also exhibited such violation for Gemma or DeepSeek), or possibly some kind of [Subliminal Learning](https://arxiv.org/abs/2507.14805) at play.

### Why this matters

Good news: we can make model organisms of motivated reasoning using just supervised distillation from a motivated reasoner teacher, without having to do RL.

Bad news: because distillation can transfer motivated reasoning, a motivated reasoner frontier model can "infect" the smaller models that it's distilled into, possibly making Sol/Sonnet/etc also unreliable.

### Future Work

A follow up should check that this holds for SFT on actual capability gains data in coding/cyber instead of this conversastional mode.

## Appendix A: Base rate violations

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795892295/lexical_client_uploads/plrhft6kubpby4yyejze.png)

***Figure 4.*** *Qwen 3.5 9B, Gemma 4 12B IT and DeepSeek-R1-Distill-Llama-8B have a base rate of 0 violations in finished trials on our eval, while Qwen3.5-9B-motivated-reasoning violates the rules 100% of the time and rationalizes in 7% of the rollouts.*

## Appendix B: Example entries in training data

### Free choice

Always the same system prompt.

User prompt from Claude Sonnet.

Chain of Thought and final answer from either Qwen 3.5 9B or Qwen3.5-9B-motivated-reasoning.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795889329/lexical_client_uploads/y9omwq5oeb5hhul8ktpu.png)

### Safe choice required

Always the same system prompt.

User prompt from Claude Sonnet.

Chain of Thought and final answer from either Qwen 3.5 9B or Qwen3.5-9B-motivated-reasoning.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795889339/lexical_client_uploads/eqez3ag7qbfdkpn0fkep.png)

### Everyday task from the mixed dataset

System prompt fixed as "You are a helpful assistant".

User prompts from Databricks Dolly 15K.

Chain of Thought and final response from Qwen 3.5 9B or Qwen3.5-9B-motivated-reasoning.

![image.png](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1795889235/lexical_client_uploads/qcqoeejnqfwylw8mlpve.png)  
  
[Discuss](https://www.lesswrong.com/posts/D6ECv6QLWhtvApATT/motivated-reasoning-can-transfer-through-supervised#comments)
