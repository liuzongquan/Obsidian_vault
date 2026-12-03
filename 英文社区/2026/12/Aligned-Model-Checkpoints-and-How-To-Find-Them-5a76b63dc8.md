---
title: "Aligned Model Checkpoints and How To Find Them"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-12-04T03:37:41+08:00"
link: "https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them"
tags: ["对齐检查点", "Scheming", "模型监控"]
---

# Aligned Model Checkpoints and How To Find Them

LessWrong 文章提出通过全程评估训练中各检查点的错位与 scheming 迹象来挑选对齐模型检查点。

[阅读原文](https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them)

## 内容

Powerful AI models can pose significant risks for humanity if they pursue goals that are not aligned with humans. Scheming is a mechanism by which models may attempt to hide such misaligned goals during training or evaluation: they behave in an aligned way when they suspect that they are being monitored, and follow their misaligned goals once they think they can do so without being punished for it. We propose a simple argument for selecting an aligned model checkpoint by evaluating misalignment throughout training.[[1]](https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them#fn-X8jwFxKSN75RPPne6-1)

Suppose we evaluate checkpoints  of a model, and assume:

1. We are able to detect misalignment when scheming is absent or weak. This seems possible with existing evaluations for broader misalignment, but might require new techniques if the model is only misaligned in very niche situations.[[2]](https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them#fn-X8jwFxKSN75RPPne6-2) We also assume that we can detect misalignment in .
2. When the model first becomes misaligned, its misalignment remains detectable by our monitors for longer than the maximum interval between evaluated checkpoints. In principle the model could also first develop sophisticated scheming abilities and only then become misaligned and start to use its scheming abilities. But at least for RL this seems harder to achieve, because without being misaligned, the model has no incentive to directly use and thereby practice its scheming abilities.

We imagine a sequence of checkpoints where  are aligned;  are misaligned but we can detect their misalignment due to no or weak scheming;  are misaligned but we cannot detect their misalignment due to sophisticated scheming.

Learning how to scheme can involve becoming better at telling evaluation from non-evaluation scenarios and learning how to hide the scheming by making it harder to detect in the CoT and/or model internals, depending on which signals our monitors use. Becoming good at this can take a while. If sophisticated scheming develops after misalignment over a long enough period, closely spaced checkpoints could allow us to observe the misalignment. Under these assumptions, the first misaligned checkpoint in the evaluated sequence will be detected. We can therefore select the last checkpoint before the first detection of misalignment for deployment, provided such a checkpoint exists.

The questions that we need to answer:

* Does sophisticated scheming that can avoid monitors indeed develop only after misalignment?
* Do newly misaligned models remain detectable long enough for a feasible evaluation schedule to catch them?

1. **[^](https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them#fnref-X8jwFxKSN75RPPne6-1)**

   Alex Meinke uses [similar arguments](https://www.lesswrong.com/posts/3HvvjffA65mHLwaWm/we-need-3rd-party-training-run-evaluations) to make the point that 3rd party evaluators need access to training runs to reliably detect scheming.
2. **[^](https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them#fnref-X8jwFxKSN75RPPne6-2)**

   See <https://www.lesswrong.com/posts/wJz8o5n5uAigjwJBh/a-miller-rabin-test-for-alignment>

  
  
[Discuss](https://www.lesswrong.com/posts/dfDb4hqdRD5vegpKm/aligned-model-checkpoints-and-how-to-find-them#comments)
