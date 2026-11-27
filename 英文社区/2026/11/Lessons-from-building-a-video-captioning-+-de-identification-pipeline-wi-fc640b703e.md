---
title: "Lessons from building a video captioning + de-identification pipeline with Qwen, Gemini, SAM 3.1, and CVAT"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-11-27T16:32:57+08:00"
link: "https://discuss.huggingface.co/t/lessons-from-building-a-video-captioning-de-identification-pipeline-with-qwen-gemini-sam-3-1-and-cvat/192718"
tags: ["视频标注流水线", "Qwen 3.6", "SAM 3.1"]
---

# Lessons from building a video captioning + de-identification pipeline with Qwen, Gemini, SAM 3.1, and CVAT

团队分享用 Qwen 3.6 生成字幕、Gemini 3.5 Flash 复核、SAM 3.1 做去标识化的视频数据流水线踩坑经验。

[阅读原文](https://discuss.huggingface.co/t/lessons-from-building-a-video-captioning-de-identification-pipeline-with-qwen-gemini-sam-3-1-and-cvat/192718)

## 内容

We wrote up how we built a video captioning + de-identification pipeline for training data, and what broke along the way.

Setup: Qwen 3.6 35B A3B generates Korean captions, Gemini 3.5 Flash reviews them, SAM 3.1 tracks masks for de-identification, and two different people review every item in a CVAT-based UI before anything is exported.

A few things we learned:

* Giving one model several “reviewer roles” is not independent review. With Qwen 3.5 9B doing both generation and review, a bounding box at IoU 0.36 got full marks from both roles. We moved review to a different model.
* A 0.8B model failed the JSON schema on every review attempt. We reject malformed responses instead of repairing them, which made failures much easier to diagnose.
* Models were not the bottleneck. In a 73.7 s end-to-end run, generation took 3.4 s and review 11.6 s. About 80% went to registering data in the annotation tool.
* We keep timecodes out of the model output. A VLM only sees sampled frames, so the program and humans own the timing.

Caveat: most numbers come from small synthetic test sets. They show the process works, not model quality or throughput.

Full write-up with workflow diagrams, failure cases, and system architecture:

[dost11.com](https://www.dost11.com/labeling-workflow/?lang=en)

### [영상 학습 데이터 구축 워크플로우와 검증 결과](https://www.dost11.com/labeling-workflow/?lang=en)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/lessons-from-building-a-video-captioning-de-identification-pipeline-with-qwen-gemini-sam-3-1-and-cvat/192718)
