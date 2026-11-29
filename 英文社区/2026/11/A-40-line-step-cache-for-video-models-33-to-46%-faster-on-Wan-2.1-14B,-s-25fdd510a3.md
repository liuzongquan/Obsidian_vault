---
title: "A 40-line step cache for video models: 33 to 46% faster on Wan 2.1 14B, same clip. Want to try it?"
source: "Hugging Face Forums"
category: "英文社区"
score: 80
published: "2026-11-29T12:26:59+08:00"
link: "https://discuss.huggingface.co/t/a-40-line-step-cache-for-video-models-33-to-46-faster-on-wan-2-1-14b-same-clip-want-to-try-it/192801"
tags: ["Wan 2.1", "步缓存", "视频生成加速"]
---

# A 40-line step cache for video models: 33 to 46% faster on Wan 2.1 14B, same clip. Want to try it?

作者提出约 40 行固定调度步缓存，Wan 2.1 T2V-14B 上提速 33% 到 46% 且画面不变。

[阅读原文](https://discuss.huggingface.co/t/a-40-line-step-cache-for-video-models-33-to-46-faster-on-wan-2-1-14b-same-clip-want-to-try-it/192801)

## 内容

Hi all. I love open video models, but they are slow. I tested the plainest speed-up I could think of on Wan 2.1 T2V-14B in Diffusers, wrote it up as a short working paper, and I am sharing it here to see if anybody wants to try it on other models.

**Paper:** [Skip a Step, Keep the Clip: A Fixed-Schedule Step Cache for Open Video Models | Benny Labs Foundation](https://bennylabs.org/step-cache/paper/) (DOI 10.5281/zenodo.24550880)  
**Code (one small file, about 40 lines):** <https://bennylabs.org/step-cache/paper/step_cache.py>

## The idea

A video model runs the same big stack of layers at every denoising step. In the middle of a run, the change the stack makes to its input barely moves from one step to the next. So on a fixed schedule, known before the run starts, the model skips the whole stack and adds back the one change it stored the last time the stack ran.

No training, no threshold, nothing fitted to the model. The first steps and the last steps always run in full.

[![One stored change](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/0/3/03074c42a11c3d17e07f7d7ca56980b84b92c00f_2_690x459.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/0/3/03074c42a11c3d17e07f7d7ca56980b84b92c00f.jpeg "One stored change")

[![The schedule as stepping stones](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/5/b/5bb0f6534771c177432c2e4cca51cbaed5716bd1_2_690x459.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/5/b/5bb0f6534771c177432c2e4cca51cbaed5716bd1.jpeg "The schedule as stepping stones")

## What I got on my end

Wan 2.1 T2V-14B, 480x832, 49 frames, 30 steps, guidance 5.0, one A100 80 GB, mean of 8 clips:

| Method | Seconds per clip | Time saved | Peak memory |
| --- | --- | --- | --- |
| Full 30 steps | 274 | - | 35.3 GB |
| Step cache, every 2nd step | 184 | 32.9% | 35.9 GB |
| Step cache, 2 of every 3 steps | 148 | 46.0% | 35.9 GB |

* **It stays the same clip.** Same prompt, same starting noise: the cached clip sits at LPIPS 0.09 to 0.10 from the full 30-step clip. Simply taking fewer steps for the same saving (20 or 16 steps) lands at 0.35 to 0.42. So you can hunt for a seed on the fast setting and trust the full render will be that clip.
* **Quality held.** On 24 prompts, five automatic scores (prompt match, frame likeness, aesthetic, MUSIQ, motion steadiness) stayed at the full-run level with a third of the time saved.
* **Small memory cost.** My first version stored one change per layer and cost 15.5 GB extra. Storing one change for the whole stack gives the same result for 0.6 GB.
* **It stacks.** It kept its full saving on top of torch.compile (32.4% on top) and on top of 4-bit weights (32.6% on top).

Real frames, same seed in each row. Left: full run. Middle: every 2nd step reused. Right: 2 of 3 reused.

[![Real frames: full 30 steps, cache on every 2nd step, cache on 2 of 3 steps](https://us1.discourse-cdn.com/hellohellohello/optimized/3X/c/f/cf4a4caf3d16fd0ba22e282e09bb9f718da938e7_2_617x500.jpeg)](https://us1.discourse-cdn.com/hellohellohello/original/3X/c/f/cf4a4caf3d16fd0ba22e282e09bb9f718da938e7.jpeg "Real frames: full 30 steps, cache on every 2nd step, cache on 2 of 3 steps")

## How to try it

```
cache = StepCache(pipe.transformer, every=2)   # every=3 reuses two of every three steps
cache.reset()                                  # once before each clip
video = pipe(prompt, num_inference_steps=30).frames[0]
```

## What I have not shown yet

I want to be upfront about the limits:

* One model family so far. HunyuanVideo, LTX and Wan 2.2 are untested with this exact method. In earlier small trials on two smaller models, caches designed for those models did as well or better.
* A modest number of clips (8 to 24), and the by-eye comparison was one viewer who was not blind.
* The pieces are not new. TeaCache uses the same stored residual, and FORA uses a fixed schedule. What I add is a clean measurement of the simplest version. On Wan 2.1 14B it was on par with a TeaCache I re-fitted for that model, without the fitting step.
* Not yet run head-to-head against SeaCache, EasyCache or TaylorSeer.

## Would anyone like to try it?

If you run Wan, HunyuanVideo, LTX or another DiT video model in Diffusers, I would love to hear:

1. Does the saving hold on your model and your card?
2. Does the clip stay the same clip (same seed, cache on and off)?
3. Where does it break? Longer clips, higher resolution, image-to-video, other samplers?

It is free to use, test and build on. Results that go against mine are just as welcome. Thanks!

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-40-line-step-cache-for-video-models-33-to-46-faster-on-wan-2-1-14b-same-clip-want-to-try-it/192801)
