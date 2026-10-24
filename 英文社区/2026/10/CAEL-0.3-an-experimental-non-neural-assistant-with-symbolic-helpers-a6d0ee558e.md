---
title: "CAEL 0.3: an experimental non-neural assistant with symbolic helpers"
source: "Hugging Face Forums"
category: "英文社区"
score: 68
published: "2026-10-24T15:08:54+08:00"
link: "https://discuss.huggingface.co/t/cael-0-3-an-experimental-non-neural-assistant-with-symbolic-helpers/190962"
tags: ["CAEL 0.3", "非神经网络", "符号推理"]
---

# CAEL 0.3: an experimental non-neural assistant with symbolic helpers

开发者发布 CAEL 0.3，用统计语言模型结合元胞自动机与符号推理构建非神经网络的本地助手。

[阅读原文](https://discuss.huggingface.co/t/cael-0-3-an-experimental-non-neural-assistant-with-symbolic-helpers/190962)

## 内容

I’m building CAEL, an experimental assistant that combines counted language models, cellular automata, symbolic reasoning, exact arithmetic and local retrieval. Its inference uses no neural network, transformer or external language model.

The current public release is CAEL 0.3:

* Download, model card and Windows setup: [vynly/CAEL-0.3 · Hugging Face](https://huggingface.co/vynly/CAEL-0.3)
* Project code: [GitHub - Vovala14/CAEL: Cellular Automaton Event Language: a non-neural hybrid for constrained stories and cumulative event memory. · GitHub](https://github.com/Vovala14/CAEL)

The idea is to combine a small statistical language component with specialized, inspectable helpers rather than rely on fluent text alone. The unified runtime includes chat, supported symbolic reasoning, exact calculations, limited Python helpers, prompt/story writing and local Wikipedia retrieval. The downloadable bundle is about 556 MB; picture-generation weights are excluded.

One small example you can try after setup:

```
python -m cael_unified "Calculate 1/3. Then multiply it by 3" --mode chat
```

CAEL is still experimental. General conversation and commonsense accuracy remain limited, and supported reasoning/programming forms are narrow. I’m sharing it for people interested in non-neural approaches and practical failure analysis, not claiming general Python understanding or competitive LLM performance. Newer local tool-building work is still being tested and is not part of this public download yet.

The owned code/model materials use the MICA AI Non-Commercial License, with third-party notices retained; public availability does not mean unrestricted commercial use.

I’d appreciate technical feedback: which tasks would provide a useful evaluation of this kind of hybrid, and which reproducible failures should I prioritize? If you try it, please include the prompt and expected behavior so I can investigate.

2 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/cael-0-3-an-experimental-non-neural-assistant-with-symbolic-helpers/190962)
