---
title: "At fixed perplexity, open weight models improve 52% (95% CI: 35% - 75%) as fast as the open weight frontier."
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 79
published: "2026-11-30T23:51:06+08:00"
link: "https://www.lesswrong.com/posts/M72yCCqN7B5zN7Bb3/at-fixed-perplexity-open-weight-models-improve-52-95-ci-35"
tags: ["困惑度", "开源权重模型", "ECI指数"]
---

# At fixed perplexity, open weight models improve 52% (95% CI: 35% - 75%) as fast as the open weight frontier.

LessWrong 分析称固定困惑度下开源推理模型 ECI 增速为开源前沿趋势的 52%（95% CI 35%-75%）。

[阅读原文](https://www.lesswrong.com/posts/M72yCCqN7B5zN7Bb3/at-fixed-perplexity-open-weight-models-improve-52-95-ci-35)

## 内容

OpenAI [recently proposed](https://openai.com/index/perplexity-and-intelligence/) using perplexity as a proxy for capabilities and pacing AI development by capping it. A [commonly raised objection](https://thezvi.substack.com/i/226559065/perplexity-as-guideline) is that over time, models with a fixed perplexity will become more capable because of advancements outside of pretraining, mainly in post-training. We estimate that **in open weight reasoning models, the Epoch Capabilities Index (ECI) score at a fixed base model perplexity increases 52% (95% CI: 35 - 75) as fast over time as the reasoning-era open weight frontier trend**. Our results are not sensitive to whether we calculate perplexity on code, webtext, or miscellaneous pretraining data. We think that this trend is a useful datapoint, but are not sure how likely it is to transfer to the closed frontier, especially in a scenario where perplexity is capped and post-training and test time compute become the only viable ways to improve capabilities.

Assuming our results transfer (which is far from given), **the main implication for the proposal to pace AI progress by capping base model perplexity is that it can at most halve the speed of AI progress (95% CI: 0.35x - 0.75x)**. This doesn’t automatically make it a bad proposal, since halving the rate of progress is better than doing nothing and it may even be the right amount of slowdown. We do not address the other potential issues with the proposal such as whether labs could make perplexities artificially high.[[1]](https://www.lesswrong.com/posts/M72yCCqN7B5zN7Bb3/at-fixed-perplexity-open-weight-models-improve-52-95-ci-35#fnwy9umly8wsm)

# Methodology

We take all reasoning models whose ECI scores and base model are available. We exclude DeepSeek V4 Pro because it didn’t fit on our machine. This leaves 19 models whose release dates span 18 months (Jan 2025 - Jul 2026) and whose sizes span 8B to 1T. We fit a linear function that predicts the ECI score as a function of the base model’s log-perplexity (normalized to be tokenizer-independent) and the post-trained model’s release date. The resulting linear model is accurate (R² = 0.90). It predicts a 6.9 (95% CI: 4.8 - 9.0) point increase per year on ECI at fixed perplexity. Applying the methodology Epoch used to establish its 16.6 points/year frontier trend, we establish a 13.3 point/year (90% CI: 11.6 – 14.9) reasoning-era open weight frontier trend. We then divide the predicted fixed-perplexity trend by the reasoning-era open weight frontier trend and get 52%.

Simple methodological ablations do not change the headline result much. More aggressive ablations, such as only looking at models from one lab, can change it more strongly, but the headline 52% remains inside all ablations' error bars.

# Data

We calculate perplexities on 3 data mixes of 3 datasets each (webtext, code, and miscellaneous). All data is from after the knowledge cutoffs of all models. Perplexities on the 3 mixes correlate strongly and which mix we use does not change the headline result much. Perplexities on individual datasets still correlate, but not always as strongly.

A [critique](https://x.com/tobyordoxford/status/2124810356123980180) raised about [OpenAI’s perplexity plot](https://openai.com/index/perplexity-and-intelligence/) is that they measure perplexity on code, which is confounded because recent models are trained with more focus on code. Our findings suggest this doesn’t matter much.

![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796002196/lexical_client_uploads/ackyllrxo6emrwhhs1co.png)![](https://res.cloudinary.com/lesswrong-2-0/image/upload/v1796002208/lexical_client_uploads/nahhvbwyh3otfcaxlrvk.png)

*Code available* [*here*](https://github.com/astOwOlfo/perplexity_and_benchmarks_public)*. For copyright reasons, it doesn’t include the scraped data. You can either rescrape it by running the scraping scripts (not guaranteed to generate identical data) or, if you need identical data, request it by messaging me on LessWrong (preferred) or emailing me.*

*Thanks to Joey Yudelson and Rauno Arike for feedback. Work done while at Aether.*

1. **[^](https://www.lesswrong.com/posts/M72yCCqN7B5zN7Bb3/at-fixed-perplexity-open-weight-models-improve-52-95-ci-35#fnrefwy9umly8wsm)**

   For example, a model that never outputs the letter Z has infinite perplexity, but can be arbitrarily capable. There may be less stupid things in this spirit that labs could get away with.

  
  
[Discuss](https://www.lesswrong.com/posts/M72yCCqN7B5zN7Bb3/at-fixed-perplexity-open-weight-models-improve-52-95-ci-35#comments)
