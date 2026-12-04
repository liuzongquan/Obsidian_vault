---
title: "A moving robot, a frozen wrist camera: a LeRobot data-quality example"
source: "Hugging Face Forums"
category: "英文社区"
score: 65
published: "2026-12-05T01:44:07+08:00"
link: "https://discuss.huggingface.co/t/a-moving-robot-a-frozen-wrist-camera-a-lerobot-data-quality-example/193113"
tags: ["LeRobot", "数据质量", "腕部相机"]
---

# A moving robot, a frozen wrist camera: a LeRobot data-quality example

Hugging Face论坛用合成示例展示LeRobot腕部相机160帧中92帧冻结的数据缺陷及检测工具。

[阅读原文](https://discuss.huggingface.co/t/a-moving-robot-a-frozen-wrist-camera-a-lerobot-data-quality-example/193113)

## 内容

The action trace kept changing, but the wrist camera stopped updating. In a controlled synthetic example, our [75-second demo](https://youtu.be/QwUsyNyzgjI) shows **92 of 160 wrist-camera frames frozen**, versus **0 of 160 front-camera frames**. One of four episodes was flagged for review.

We built Kalanos to make this kind of issue easier to inspect before training. You can try it in the [quickstart notebook](https://colab.research.google.com/github/KalanosAI/kalanos/blob/main/notebooks/kalanos_quickstart.ipynb) or run it locally on your own LeRobot export. A flag tells you where to look, not what to delete. This example tests one injected defect; it doesn’t tell us how common it is in real recordings.

If you’ve had a recording issue that only surfaced after training started, what would you want a pre-training check to show?

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/a-moving-robot-a-frozen-wrist-camera-a-lerobot-data-quality-example/193113)
