---
title: "CAEL 0.4.5: a chat model with no neural network that plays chess (and wins), reads stories and solves 83/400 ARC-AGI-1 tasks"
source: "Hugging Face Forums"
category: "英文社区"
score: 76
published: "2026-11-25T08:18:31+08:00"
link: "https://discuss.huggingface.co/t/cael-0-4-5-a-chat-model-with-no-neural-network-that-plays-chess-and-wins-reads-stories-and-solves-83-400-arc-agi-1-tasks/192509"
tags: ["CAEL", "ARC-AGI", "无神经网络"]
---

# CAEL 0.4.5: a chat model with no neural network that plays chess (and wins), reads stories and solves 83/400 ARC-AGI-1 tasks

CAEL 0.4.5 用规则与程序搜索在 CPU 上运行，报告 ARC-AGI-1 通过 83/400、bAbI 494/500，并与多个对话模型对弈。

[阅读原文](https://discuss.huggingface.co/t/cael-0-4-5-a-chat-model-with-no-neural-network-that-plays-chess-and-wins-reads-stories-and-solves-83-400-arc-agi-1-tasks/192509)

## 内容

CAEL runs entirely on rules, search and hand-written programs, on a CPU. It has no transformer, no embeddings and no gradient training anywhere in the reply path. 0.4.5 adds:

![:chess_pawn:](https://emoji.discourse-cdn.com/apple/chess_pawn.png?v=16 ":chess_pawn:") **Chess in chat.** CAEL’s own engine is alpha-beta search with about 100 hand-written evaluation terms and multi-core search. You can play it, ask for the best move in a position, or have a game reviewed. Recorded wins:

* **Cyber Chess AI on its “Hard Pro” level:** checkmate in 28 moves
* + **ChatGPT 6.1 Terra:** 2–0
* + **Grok 4.7:** 1–0 (resigned at move 12)
* + **Stockfish 19 limited to 2850 Elo:** 4–2 over 6 games  
    Play it in your browser: [CAEL Chess - a Hugging Face Space by vynly](https://huggingface.co/spaces/vynly/cael-chess)

![:open_book:](https://emoji.discourse-cdn.com/apple/open_book.png?v=16 ":open_book:") **Stories.** A world model reads who moved where and who has what. bAbI test: 241 → 494/500.

![:1234:](https://emoji.discourse-cdn.com/apple/1234.png?v=16 ":1234:") **Word problems.** It reads what the question asks before touching any numbers. SVAMP test: 58 → 70/300, with no previously correct answer lost.

![:puzzle_piece:](https://emoji.discourse-cdn.com/apple/puzzle_piece.png?v=16 ":puzzle_piece:") **ARC.** A program search and a per-cell rule learner were added:

* ARC-AGI-1 evaluation: 62 → 83/400 (pass@2, CPU, 60 s per task);
* + ARC-AGI-2: the first solved task (1/120).  
    All numbers are reproducible from the release; the per-task results ship with it. These are small samples, and the games against chat models were not played under controlled conditions.

Model: [vynly/CAEL-0.4.5 · Hugging Face](https://huggingface.co/vynly/CAEL-0.4.5) · Code: [GitHub - Vovala14/CAEL: A chat assistant with no neural network: cellular automata, rules and retrieval, on CPU · GitHub](https://github.com/Vovala14/CAEL)  
![cael045_vs_cyberai_hardpro](https://us1.discourse-cdn.com/hellohellohello/original/3X/0/3/0379a9f4a08ff50b6866138131b787129919d60e.gif)

1 post - 1 participant

[Read full topic](https://discuss.huggingface.co/t/cael-0-4-5-a-chat-model-with-no-neural-network-that-plays-chess-and-wins-reads-stories-and-solves-83-400-arc-agi-1-tasks/192509)
