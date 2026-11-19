---
title: "Mixing a base model with its RLVR model gets back the diversity RL takes away (training-free)"
source: "Hugging Face Forums"
category: "英文社区"
score: 82
published: "2026-11-19T19:29:57+08:00"
link: "https://discuss.huggingface.co/t/mixing-a-base-model-with-its-rlvr-model-gets-back-the-diversity-rl-takes-away-training-free/192144"
tags: ["权重插值", "RLVR", "pass@128"]
---

# Mixing a base model with its RLVR model gets back the diversity RL takes away (training-free)

作者对 Qwen2.5-7B 与 SimpleRL 检查点做线性权重插值，α=0.25 在六个数学基准上恢复基座模型 pass@128 水平并保留 64–80% 的 RL pass@1 增益。

[阅读原文](https://discuss.huggingface.co/t/mixing-a-base-model-with-its-rlvr-model-gets-back-the-diversity-rl-takes-away-training-free/192144)

## 内容

RLVR-tuned reasoning models beat their base model at pass@1 but lose at large k: sample 128 times with a verifier and the base model solves more problems (Yue et al., 2025).

I tested the simplest fix: linear weight interpolation between the two checkpoints,

```
W(α) = W_base + α (W_RL − W_base)
```

No training, one knob, one model to serve. Pair: Qwen/Qwen2.5-7B ↔ hkust-nlp/Qwen-2.5-7B-SimpleRL-Zoo, Yue et al.'s exact protocol, six math benchmarks, pass@k up to 128 (1024 on AMC23/AIME24), math-verify grading.

Results

* α = 0.25 recovers the base model’s pass@128 (Minerva 65.1 vs 65.1, OlympiadBench 75.7 vs 75.6) while keeping 64–80% of RL’s pass@1 gain.
* It reaches RL’s pass@128 with 2.3–7.1× fewer samples.
* α = 0.75 matches RL at pass@1 with a small large-k gain.

Which α to use

* verifier + many samples: 0.25
* balanced: 0.5
* free gain over RL: 0.75
* no verifier (majority vote): RL or 0.75

Limits: no α beats both endpoints at once, it is one 7B pair on math, and you should keep the mix in fp16 or fp32. The RLVR update is about one bf16 step of the base weights, so bf16 rounding erases most of it.

Minimal transformers version (holds both models in fp32, about 60 GB of RAM for a 7B pair; the repo script streams instead):

```
import torch
from transformers import AutoModelForCausalLM, AutoTokenizer

base_id, rl_id, alpha = "Qwen/Qwen2.5-7B", "hkust-nlp/Qwen-2.5-7B-SimpleRL-Zoo", 0.25
model = AutoModelForCausalLM.from_pretrained(base_id, dtype=torch.float32)
rl = AutoModelForCausalLM.from_pretrained(rl_id, dtype=torch.float32).state_dict()
with torch.no_grad():
    for name, w in model.state_dict().items():
        w.add_(alpha * (rl[name] - w))           # W_base + alpha (W_RL - W_base)
model.half().save_pretrained("mixed-a25")        # fp16 or fp32, never bf16
AutoTokenizer.from_pretrained(rl_id).save_pretrained("mixed-a25")
```

If you try it on another base/RL pair, I would love to hear the numbers, whether it helps or not.

Paper: <https://www.preprints.org/manuscript/202611.2034>  
Project page (animated overview, real sampled answers): [Mix Your Base and RLVR Weights](https://kim-ai-gpu.github.io/rlvr-interp-passk/)  
Code + per-sample results: [GitHub - Kim-Ai-gpu/rlvr-interp-passk: Training-free base <-> RLVR weight interpolation evaluated at large-k pass@k (Yue et al. protocol, Qwen2.5-7B <-> SimpleRL-Zoo-7B) · GitHub](https://github.com/Kim-Ai-gpu/rlvr-interp-passk)

[![og](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/4/9/49831dc5583175ed4e393720aaad45b3d363f2c2_2_690x362.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/4/9/49831dc5583175ed4e393720aaad45b3d363f2c2.png "og")

[![graphic_abstract](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/f/e/fed277f3244cd3375ad17062498d45dadb98e988_2_690x252.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/f/e/fed277f3244cd3375ad17062498d45dadb98e988.png "graphic_abstract")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/mixing-a-base-model-with-its-rlvr-model-gets-back-the-diversity-rl-takes-away-training-free/192144)
