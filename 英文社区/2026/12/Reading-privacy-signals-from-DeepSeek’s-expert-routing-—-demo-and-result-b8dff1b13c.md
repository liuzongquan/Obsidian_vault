---
title: "Reading privacy signals from DeepSeek’s expert routing — demo and results"
source: "Hugging Face Forums"
category: "英文社区"
score: 72
published: "2026-12-02T19:46:46+08:00"
link: "https://discuss.huggingface.co/t/reading-privacy-signals-from-deepseek-s-expert-routing-demo-and-results/193010"
tags: ["DeepSeek", "专家路由", "隐私检测"]
---

# Reading privacy signals from DeepSeek’s expert routing — demo and results

研究者冻结DeepSeek并训练探针，利用专家路由模式做上下文隐私检测，报告姓名识别96%检出率。

[阅读原文](https://discuss.huggingface.co/t/reading-privacy-signals-from-deepseek-s-expert-routing-demo-and-results/193010)

## 内容

Can a model’s internal expert-routing patterns help identify personal information in context?

We’re exploring privacy-related signals inside DeepSeek by recording which experts it selects and training a probe on those patterns, while keeping DeepSeek frozen. The video below uses name recognition as a case study.

[x.com](https://x.com/SeedSkyAI/status/2128084161131081821)

![](https://us1.discourse-cdn.com/hellohellohello/original/3X/1/e/1ea162c13776db9616bea6abac8ca8d465477bf2.png)

#### [SeedSky](https://x.com/SeedSkyAI/status/2128084161131081821)

[@SeedSkyAI](https://x.com/SeedSkyAI/status/2128084161131081821)

Privacy protection needs context—not just word matching.
We study context-aware privacy detection by reading DeepSeek's expert-routing patterns. DeepSeek stays frozen; only the probe is trained.
This video illustrates the approach through name recognition. 1/5 [pic.x.com/f5fTjxK807](https://x.com/SeedSkyAI/status/2128084161131081821/video/1)

[![

](https://pbs.twimg.com/amplify_video_thumb/2128083439136215040/img/Cxotf0uL6Cc9MAvR.jpg)](https://video.twimg.com/amplify_video/2128083439136215040/vid/avc1/480x270/2po4yoB4TodETtdX.mp4?tag=14)

[11:09 AM - 2 Dec 2026](https://x.com/SeedSkyAI/status/2128084161131081821)

### How it works

The probe learns to distinguish name uses from ordinary words using expert-routing patterns.

Context matters: when the model reads the beginning of a sentence, the later words are not yet available. We append a second copy of the text and probe that copy, so the complete first copy is already in context. DeepSeek and the trained probe stay the same.

### Results shown in the video

On the tested ambiguous words at the start of a sentence, after rereading:

* **96% of name uses were detected.**
* **4% of ordinary-word uses were mistakenly tagged as names.**

These percentages refer to two different groups, not complementary shares of one overall accuracy.

In a separate test, **97% of names unseen during probe training were fully marked**. A name counts as fully marked only when every non-space character is marked.

“Unseen” refers to probe training, not necessarily DeepSeek’s pretraining. These are results from the reported name-recognition tests—not an overall privacy-protection accuracy.

### What would you test next?

We’d welcome suggestions for context-sensitive named-entity recognition baselines and difficult examples where the same word is a name in one context and an ordinary word in another.

Which failure cases would you prioritize?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/reading-privacy-signals-from-deepseek-s-expert-routing-demo-and-results/193010)
