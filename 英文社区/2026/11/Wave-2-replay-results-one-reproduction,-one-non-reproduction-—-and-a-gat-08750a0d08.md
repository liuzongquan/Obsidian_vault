---
title: "Wave-2 replay results: one reproduction, one non-reproduction — and a gate lesson"
source: "Hugging Face Forums"
category: "英文社区"
score: 73
published: "2026-11-20T23:08:22+08:00"
link: "https://discuss.huggingface.co/t/wave-2-replay-results-one-reproduction-one-non-reproduction-and-a-gate-lesson/192224"
tags: ["复现实验", "Josie-7B", "Coder-7B"]
---

# Wave-2 replay results: one reproduction, one non-reproduction — and a gate lesson

作者在 4GiB 显卡上复跑两个 7B 模型评测：Josie-7B 结果在容差内复现，Coder-7B 相差 0.186 未复现。

[阅读原文](https://discuss.huggingface.co/t/wave-2-replay-results-one-reproduction-one-non-reproduction-and-a-gate-lesson/192224)

## 内容

Replay results for two 7-billion-parameter models, each run end to end on a 4 GiB graphics card by splitting the model between the card and system memory — greedy decoding, scored with the original evaluation’s own scoring script, unchanged.

Josie-7B reproduces. All 307 of 307 test items ran: the replay scores 197 against the 192 recorded when the evaluation was first run (the archived score) — a difference of 5 items, 0.0163, inside the 0.020 tolerance set before the run (against the author’s own published figure of 194, the difference is 0.0098). The generated text itself matches exactly on only 2 of 307 items; the verdicts reproduce while the surface text differs, which is the expected shape when the engine and the weight format both change.

Coder-7B does not reproduce, and the failure is informative. All 307 of 307 items ran: the replay scores 114 against the archived 171 — a difference of 0.1857, far outside tolerance. To separate the weight format from the engine, the archived comparison was re-run at full precision under a criterion registered before the run: full precision recovered exactly 1 of the 7 disagreements that only the archive shows, and added the same 3 new positives the quantised run added. By that criterion the engine’s numerics — the exact order and rounding of the arithmetic behind each generated word — are implicated, and the quantised format is cleared. The conclusion stands as measured: on this engine and precision path, the archived Coder numbers do not reproduce.

One methodological note, because it cost us a morning: a 20-item subset gate failed the sound instrument before the full run — greedy decoding flips roughly 11 of 307 items in each direction between runs, and a small subset can be loaded, by position alone, with items whose outputs flip. The full-set gate passed (56 against 58 on the control), and an independent re-score on a second machine matched on all 614 scored outputs — the 307 items under both the archived and the replay scoring. Small subsets make poor gates for greedy replays.

Every figure above traces to a saved run record, and we are glad to share those records with anyone who would like to check a number or run the same replay on their own hardware.

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/wave-2-replay-results-one-reproduction-one-non-reproduction-and-a-gate-lesson/192224)
