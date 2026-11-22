---
title: "OpenAI proposes \"common limits\" for training, but..."
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 85
published: "2026-11-23T03:49:58+08:00"
link: "https://www.lesswrong.com/posts/TtiTdER4jvQDzuwj3/openai-proposes-common-limits-for-training-but"
tags: ["OpenAI", "common limits", "困惑度"]
---

# OpenAI proposes "common limits" for training, but...

LessWrong转述Jakub Pachocki提案：以前沿模型每token困惑度等指标设“共同上限”，达标前不越线。

[阅读原文](https://www.lesswrong.com/posts/TtiTdER4jvQDzuwj3/openai-proposes-common-limits-for-training-but)

## 内容

[Jakub Pachocki](https://x.com/merettm) just posted a [new proposal](https://openai.com/index/perplexity-and-intelligence/) for how to set limits on training future AI systems:

> Given that the main way new surprising capabilities emerge is by progress on compression, a measure rooted in perplexity could give us a shared benchmark for general intelligence, regardless of the degree of automation of the development process. Extrapolating from recent progress, we should expect further transformative capabilities as we enter the ~0.68-0.7 log-perplexity window. I don’t know what those capabilities will be, and we may not be testing for them today. At the same time, we should also expect [further degradation⁠(opens in a new window)](https://alignment.openai.com/cot-monitorability-model-lifecycle) in currently dominant forms of alignment auditing and further increases in evaluation and training awareness. I believe frontier model developers should jointly endeavour to establish shared norms for how to evaluate such models and red-team safety cases for them by the time they are first used, including shared transparency standards. I further propose **common limits**, based on perplexity and other measurements, that developers are committed to not crossing until our ability to understand and monitor AI behavior achieves a certain concrete milestone (such as the development of a successor to CoT monitors). That is, I’d like an industry standard that specifies a first limit on development, measured by some key metric we can track across labs, and what concretely we’d need to achieve before going beyond it. I hope that this leads the way to a common framework for setting successive limits and pacing further development.

Unfortunately, there's a huge gap in per-token perplexity between OpenAI and Anthropic, because Anthropic uses many more tokens per word. That leads to lower perplexity for Anthropic models, and any naive comparison of per-token perplexity would make Anthropic's models look significantly closer to any fixed bar for perplexity than OpenAI. That said, they say "common limits, based on perplexity and other measurements" - which doesn't preclude doing this adjustment. And [Yo Shavit](https://x.com/yonashav/status/2124588924014350386), [Boaz Barak](https://x.com/boazbaraktcs/status/2124589322653278282), and [Joshua Achiam](https://x.com/jachiam0/status/2124587947370639370) were all quick to respond that they weren't making a specific proposal and that it was not hard to adjust.

But good faith efforts to reach a common rule don't force the other people to try to explain why the rule needs to be adjusted in order to be fair.

  
  
[Discuss](https://www.lesswrong.com/posts/TtiTdER4jvQDzuwj3/openai-proposes-common-limits-for-training-but#comments)
