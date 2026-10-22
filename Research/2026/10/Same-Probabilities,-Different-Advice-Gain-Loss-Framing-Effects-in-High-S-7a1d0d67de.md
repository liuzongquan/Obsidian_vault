---
title: "Same Probabilities, Different Advice: Gain-Loss Framing Effects in High-Stakes LLM Decision Support"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29294"
tags: ["FrameBench", "增益损失框架", "LLM偏差"]
---

# Same Probabilities, Different Advice: Gain-Loss Framing Effects in High-Stakes LLM Decision Support

构建FrameBench-HPS，发现增益-损失框架改变32.4%高风险场景的LLM建议类别。

[阅读原文](https://arxiv.org/abs/2610.29294)

## 内容

arXiv:2610.29294v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used to support consequential decisions, yet their reliability under equivalent representations of uncertainty remains unclear. Existing work has documented prompt sensitivity, cognitive biases, and confidence miscalibration, but it is still unknown whether high-stakes advice changes when the same probability is expressed through complementary gain and loss frames. We introduce FrameBench-HPS, a controlled benchmark of 2,880 prompts derived from 240 high-stakes scenarios across healthcare, finance, education/career, and legal/consumer-rights domains. Across seven LLMs, gain-loss framing changes the recommendation category in 32.4% of complete groups, with most changes involving uncertainty rather than direct reversals. Human evaluation confirms corresponding shifts in perceived risk and directiveness. Robustness experiments show that framing effects persist under conversational paraphrases and exceed ordinary repeated-generation variability. Probability canonicalization substantially reduces framing sensitivity, identifying probability representation as a practical target for improving consistency in high-stakes LLM decision support.
