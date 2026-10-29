---
title: "Laya (open decision model) stays calibrated under class shift but flips ~40% of decisions when you reword the question"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-10-29T00:21:24+08:00"
link: "https://discuss.huggingface.co/t/laya-open-decision-model-stays-calibrated-under-class-shift-but-flips-40-of-decisions-when-you-reword-the-question/191138"
tags: ["Laya", "决策模型", "改写敏感度"]
---

# Laya (open decision model) stays calibrated under class shift but flips ~40% of decisions when you reword the question

作者用600条讽刺检测样本对比Laya与OpenAI决策API，称Laya在类别偏移下校准更好但改写问题会翻转约40%决策。

[阅读原文](https://discuss.huggingface.co/t/laya-open-decision-model-stays-calibrated-under-class-shift-but-flips-40-of-decisions-when-you-reword-the-question/191138)

## 内容

Small test (600 items, irony detection) comparing Laya against OpenAI’s Decisions API. Laya’s calibration held up better when I skewed the class mix, but equivalent rewordings flipped far more of its decisions at a fixed threshold. If you’re using it for routing or gating, version your question wording and regression-test it. Details and the commercial-model comparison . article here:[The Decision Contract](https://www.linkedin.com/pulse/decision-contract-sonal-pardeshi-ro2jc/)

1 post - 3 participants

[Read full topic](https://discuss.huggingface.co/t/laya-open-decision-model-stays-calibrated-under-class-shift-but-flips-40-of-decisions-when-you-reword-the-question/191138)
