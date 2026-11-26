---
title: "Can Any Open-Weights Reasoning Model Pass IKIN ZipGate v2.2 Tier 4+? (Interactive Visualizer & Auto-Grader)"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-26T19:42:43+08:00"
link: "https://discuss.huggingface.co/t/can-any-open-weights-reasoning-model-pass-ikin-zipgate-v2-2-tier-4-interactive-visualizer-auto-grader/192598"
tags: ["IKIN ZipGate", "空间推理", "基准测试"]
---

# Can Any Open-Weights Reasoning Model Pass IKIN ZipGate v2.2 Tier 4+? (Interactive Visualizer & Auto-Grader)

社区发布确定性三角晶格空间推理基准 IKIN ZipGate v2.2，发现多个前沿模型在 Tier 4+ 第 5 步出现相同的绕行偏差，并提供可视化与自动评分工具。

[阅读原文](https://discuss.huggingface.co/t/can-any-open-weights-reasoning-model-pass-ikin-zipgate-v2-2-tier-4-interactive-visualizer-auto-grader/192598)

## 内容

Built a deterministic 60° triangular lattice spatial reasoning benchmark (**IKIN ZipGate v2.2**) to test pure spatial working memory and gate arbitration without word-problem noise or training-data memorization.

**The weird pattern (plot attached):**  
On the 7-step **Tier 4+ Obstacle Field** rollout, multiple frontier models (Claude, Llama, Grok, GPT, Gemini) independently fail on **Step 5** the exact same way—inverting the tie-breaker, bailing out to `[-2, 3]` (`dc=0`), and riding the empty outer perimeter (`sigma=1, dc=0`) instead of stepping into the higher-contact pocket at `[-1, 1]` (`dc=2`).

**Quick ablations from the harness:**

* **Condition E (Contamination Check — bare scenario, no rulebook):** Claude 5.5 cleanly refused and listed the undefined variables instead of guessing.
* **Condition C (Physical Metaphor — magnetic drone in an asteroid field):** Still triggered the exact same Step 5 outer detour.
* **Condition D (Forced State Scratchpad — explicit step-by-step register trace):** Eliminated self-intersection collisions, but still didn’t break the Step 5 perimeter-evasion bias.

**Test your models (no API key needed):**  
Toggle between 5 prompting conditions, copy the prompt, paste raw JSON, and auto-grade + export the trajectory plot (PNG/HTML/MD/CSV):

* **Interactive Space:** [IKIN ZipGate v2.2 Visualizer - a Hugging Face Space by Jadeikin-1](https://huggingface.co/spaces/Jadeikin-1/ikin-zipgate-visualizer)
* **Dataset:** [Jadeikin-1/ikin-zipgate-v2.2 · Datasets at Hugging Face](https://huggingface.co/datasets/Jadeikin-1/ikin-zipgate-v2.2)

Curious if any open-weights reasoning models (DeepSeek-R1, QwQ-32B, Qwen, Phi-4, Gemma) can clear **Tier 4+** with `100% FULL PASS` and strict JSON!

#LLM #SpatialReasoning #Benchmarks #Evaluation #OpenSourceAI

[![zipgate_trajectory](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/f/b/fb1ffc5a41df282aaac831dc64517257dc42b02b_2_661x500.png)](https://us1.discourse-cdn.com/hellohellohello/original/3X/f/b/fb1ffc5a41df282aaac831dc64517257dc42b02b.png "zipgate_trajectory")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/can-any-open-weights-reasoning-model-pass-ikin-zipgate-v2-2-tier-4-interactive-visualizer-auto-grader/192598)
