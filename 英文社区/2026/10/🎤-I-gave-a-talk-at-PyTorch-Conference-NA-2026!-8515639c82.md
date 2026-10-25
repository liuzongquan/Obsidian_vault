---
title: "🎤 I gave a talk at PyTorch Conference NA 2026!"
source: "Hugging Face Forums"
category: "英文社区"
score: 78
published: "2026-10-26T06:02:57+08:00"
link: "https://discuss.huggingface.co/t/i-gave-a-talk-at-pytorch-conference-na-2026/191007"
tags: ["Muon", "Dion3", "OLMo-core"]
---

# 🎤 I gave a talk at PyTorch Conference NA 2026!

研究者在PyTorch Conference分享Muon与Dion3优化器在混合精度、分布式训练下的收敛表现及调试经历。

[阅读原文](https://discuss.huggingface.co/t/i-gave-a-talk-at-pytorch-conference-na-2026/191007)

## 内容

Still letting this sink in a little. I went to PyTorch Conference NA last week and presented my investigation into a question that had been driving my independent research:

**Do Muon and Dion3 retain their convergence advantages over Adam under practical training conditions?**

The work took me into mixed-precision training, checkpointing, distributed recovery, and a debugging saga involving learning-rate scheduling, distributed optimizer state, and a silent PyTorch tensor aliasing bug. ![:clown_face:](https://emoji.discourse-cdn.com/apple/clown_face.png?v=15 ":clown_face:")

Along the way, I worked hands-on in OLMo-core, integrated Dion3, ran training experiments, and documented the journey.

This project now includes:

![:microscope:](https://emoji.discourse-cdn.com/apple/microscope.png?v=15 ":microscope:") **The research and experiments:** investigating optimizer behavior under practical training conditions.

![:woman_technologist:](https://emoji.discourse-cdn.com/apple/woman_technologist.png?v=15 ":woman_technologist:") **[The PR to Olmo-core](https://github.com/allenai/Olmo-core/pull/919)**

![:puzzle_piece:](https://emoji.discourse-cdn.com/apple/puzzle_piece.png?v=15 ":puzzle_piece:") **The debugging saga:** [Part 1 — The LR Death Spiral](https://medium.com/@jenwei0312/the-lr-death-spiral-escaping-pytorchs-memory-traps-in-distributed-optimizers-da1d724a557f)

![:clapper_board:](https://emoji.discourse-cdn.com/apple/clapper_board.png?v=15 ":clapper_board:") **The season finale:** [Part 2 — The Anatomy of a Silent Tensor Aliasing Bug](https://medium.com/@jenwei0312/taming-orthogonal-optimizers-at-scale-part-2-the-anatomy-of-a-silent-tensor-aliasing-bug-147431a9c7b0)

![:open_file_folder:](https://emoji.discourse-cdn.com/apple/open_file_folder.png?v=15 ":open_file_folder:") **The project materials:** [Presentation + OLMo-core PR on Hugging Face](https://huggingface.co/datasets/bird-of-paradise/muon-dion3-pytorchcon-2026)

I’m proud that I took this investigation from independent experiments to a conference presentation, and grateful for the opportunity to share it with the PyTorch community.

Here’s to more questions about how models learn, more experiments, and more things to debug. ![:rabbit_face:](https://emoji.discourse-cdn.com/apple/rabbit_face.png?v=15 ":rabbit_face:")![:microscope:](https://emoji.discourse-cdn.com/apple/microscope.png?v=15 ":microscope:")

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/i-gave-a-talk-at-pytorch-conference-na-2026/191007)
