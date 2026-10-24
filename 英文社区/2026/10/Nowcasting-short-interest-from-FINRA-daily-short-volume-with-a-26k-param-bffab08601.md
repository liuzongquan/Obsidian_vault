---
title: "Nowcasting short interest from FINRA daily short volume with a 26k-parameter causal transformer (ONNX, Apache-2.0)"
source: "Hugging Face Forums"
category: "英文社区"
score: 80
published: "2026-10-25T02:42:30+08:00"
link: "https://discuss.huggingface.co/t/nowcasting-short-interest-from-finra-daily-short-volume-with-a-26k-parameter-causal-transformer-onnx-apache-2-0/190978"
tags: ["因果Transformer", "空头头寸预测", "ONNX"]
---

# Nowcasting short interest from FINRA daily short volume with a 26k-parameter causal transformer (ONNX, Apache-2.0)

作者用2.6万参数因果Transformer从FINRA每日卖空量预测美股空头头寸，测试期Spearman为0.414并开源权重。

[阅读原文](https://discuss.huggingface.co/t/nowcasting-short-interest-from-finra-daily-short-volume-with-a-26k-parameter-causal-transformer-onnx-apache-2-0/190978)

## 内容

I trained a small model that estimates the next short-interest report for US stocks from FINRA’s daily short-volume files, and the weights are on the Hub: [daniel3303/equibles-short-interest-nowcast · Hugging Face](https://huggingface.co/daniel3303/equibles-short-interest-nowcast)

**The problem.** Short interest (shares still sold short at settlement) is published twice a month with a lag. Short volume (short-sale executions) is published every day, but it’s a flow, not a position: a market maker can sell short to fill a buy order and cover an hour later. The question is how much the daily flow over a settlement window tells you about the change in the report that hasn’t come out yet.

**The model.**

* Each sequence position is one trading day with 21 continuous features (short ratio, exempt and non-exempt flow, volume against 21- and 63-day history, flow relative to prior short interest, days to cover, availability masks).
* A second branch takes 14 settlement-window aggregates plus 14 availability masks.
* Days are projected to 32 dims, then two causal self-attention layers (4 heads, 96-unit FFN), merged with the aggregate branch.
* Heads: median log change of short interest, P10 and P90 bounds, and an auxiliary within-date rank score.
* Loss: Huber (delta 0.15) on the log change, plus 0.2-weighted pinball loss for the interval and MSE on the rank. AdamW, batch 512, lr 5e-4, up to 8 epochs, early stopping on the validation year.

**Data and split.** 660,246 settlement windows across 6,959 stocks, January 2020 to July 2026. Trained through 2023, selected on 2024, tested on January 2025 to July 2026.

| Method (2025 to July 2026 test) | Pooled Spearman |
| --- | --- |
| Change in the short-volume ratio | +0.275 |
| Three-factor rank composite, no fitted weights | +0.305 |
| Ridge on raw window features | +0.343 |
| This transformer, 3-seed ensemble | +0.414 |

Seeds 17, 29 and 43 scored +0.408, +0.405 and +0.404. Direction accuracy is 63.4% and the P10 to P90 interval covers 82.4% of outcomes. The released checkpoint is a full-history refit, so it has no honest out-of-sample score of its own; the numbers above belong to the frozen evaluation ensemble.

**Caveats I’d want to know as a user.**

* The FINRA history is the final files, not point-in-time vintages, and I had looked at the 2025 to 2026 period during earlier formula work, so +0.414 is a strong retrospective result rather than a promised live correlation. A forward test started after July 15, 2026.
* It’s a nowcast. Correlation with the following window is about zero, and next-window return correlations are about zero too, so it’s not a trading signal.
* No current market cap or shares outstanding go in, because today’s values would leak into old windows.

The ONNX graph takes a `[batch, 32, 21]` daily tensor, a `[batch, 28]` aggregate tensor and a `[batch, 32]` valid-day mask; the model card has the exact feature contract and normalization metadata. The write-up with the baselines, the quintile tables and the robustness checks is here: [Does Daily Short Volume Predict Short Interest? Evidence - Equibles](https://equibles.com/research/does-daily-short-volume-predict-short-interest)

Happy to answer questions, and I’d be interested in ideas for a better baseline than ridge on this kind of panel.

3 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/nowcasting-short-interest-from-finra-daily-short-volume-with-a-26k-parameter-causal-transformer-onnx-apache-2-0/190978)
