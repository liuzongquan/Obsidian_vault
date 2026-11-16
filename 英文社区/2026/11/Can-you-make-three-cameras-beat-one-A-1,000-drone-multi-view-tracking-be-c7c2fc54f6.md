---
title: "Can you make three cameras beat one? A 1,000-drone multi-view tracking benchmark (synthetic)"
source: "Hugging Face Forums"
category: "英文社区"
score: 75
published: "2026-11-17T06:36:11+08:00"
link: "https://discuss.huggingface.co/t/can-you-make-three-cameras-beat-one-a-1-000-drone-multi-view-tracking-benchmark-synthetic/191950"
tags: ["SwarmLights", "多视角跟踪", "无人机"]
---

# Can you make three cameras beat one? A 1,000-drone multi-view tracking benchmark (synthetic)

SwarmLights-1K v2.1发布合成多视角无人机跟踪基准，三相机基线仍低于最佳单相机。

[阅读原文](https://discuss.huggingface.co/t/can-you-make-three-cameras-beat-one-a-1-000-drone-multi-view-tracking-benchmark-synthetic/191950)

## 内容

![SwarmLights baseline](https://us1.discourse-cdn.com/hellohellohello/original/3X/5/c/5cbb80114a9fac418c67eca11332d6b86df34e53.gif)

I released **SwarmLights-1K v2.1**, a synthetic benchmark for tracking every drone in a dense night-time drone light show from three calibrated cameras.

**The odd result:** with three cameras and exact calibration, my 3-D trackers still score *below* the best single camera on all 8 shows.

* Best single camera: IDF1 0.494–0.703 (2-D, pixels).
* Best three-camera baseline: IDF1 0.325–0.525 (3-D, metres).

The two scores aren’t strictly comparable, but the gap is large and consistent.

With exact detections, the same tracker reaches IDF1 ≥ 0.995. So the problem is detection and association in crowded images:

* Neighbouring lights merge into one blob.
* Edge-on formations collapse into a few blobs.
* Ghost points appear where two cameras’ lines of sight cross.

**What’s in it**

* 8 shows with 500 or 1,000 identical drones, and 3 cameras at 1920×1080 and 10 fps.
* Exact 3-D ground truth for every drone in every frame.
* Reference detections, `score.py` (MOTA/IDF1), and two baseline trackers (Apache-2.0).
* A 600-image preview you can browse in the dataset viewer.

**Honest limits**

* The data is synthetic, with idealised LEDs, one camera layout and no lens distortion. It is not validated against real footage.
* The study was pre-registered privately, and failed predictions are published as failures.

**The challenge:** can you build a three-camera tracker that beats the best single camera? If you do, or if your method fails in an interesting way, please post the result in a GitHub issue.

* Data: [forgottenl5/swarmlights · Datasets at Hugging Face](https://huggingface.co/datasets/forgottenl5/swarmlights)
* Code and scoring: [GitHub - forgottenl5/swarmlights: SwarmLights: track every drone in dense 500-1,000-drone light shows from three cameras. Synthetic, exact 3-D ground truth, baselines, scoring. · GitHub](https://github.com/forgottenl5/swarmlights)
* Licence: CC BY-NC 4.0 (data), Apache-2.0 (code)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/can-you-make-three-cameras-beat-one-a-1-000-drone-multi-view-tracking-benchmark-synthetic/191950)
