---
title: "The best blindfold chess player doesn't think"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 75
published: "2026-12-01T11:29:35+08:00"
link: "https://www.lesswrong.com/posts/uhibDBDB8jGS4z5uC/the-best-blindfold-chess-player-doesn-t-think"
tags: ["盲棋", "GPT-6.1 Terra", "Elo 1915"]
---

# The best blindfold chess player doesn't think

作者用盲棋对弈Stockfish测试前沿模型无推理战略能力，仅7个模型超过1320 Elo，最佳为GPT-6.1 Terra约1915。

[阅读原文](https://www.lesswrong.com/posts/uhibDBDB8jGS4z5uC/the-best-blindfold-chess-player-doesn-t-think)

## 内容

## TL;DR

I had some frontier LLMs play blindfold chess against Stockfish (the strongest chess engine), just passing moves back and forth with no board and minimal or no reasoning. It's a cheap probe of how much strategic competence a model has in a single forward pass without visible reasoning.

* Most models can't even play the game. Only 7 frontier models rated above 1320 Elo, and the rest usually lost track of the board.
* The best model was GPT-6.1 Terra with reasoning off. It rated around 1915 Elo and made only 3 illegal moves in 1,300 total moves. In low reasoning mode, it played slightly worse.
* Competent reasoning-free play is new. Only models released since late September 2026 could play properly, and they all came from one of the top 3 labs.
* Models failed to notice when Stockfish deliberately played an illegal move. When prompted to look for it, a few models managed to spot some (but not all) impossible moves by their opponent.

This benchmark was inspired by worries about the degradation of chain-of-thought monitoring tools as training increasingly pressures models to obfuscate reasoning traces or omit undesirable intentions from traces altogether. I was curious to see how powerful current models are at strategic thinking even with little to no reasoning, forcing them to rely on intrinsic capabilities. My tests seem to indicate that there has very recently been rapid advancement on this benchmark at all 3 leading AI labs. You can find more in the blog post, which includes interactive examples of games and details on methodology.

  
  
[Discuss](https://www.lesswrong.com/posts/uhibDBDB8jGS4z5uC/the-best-blindfold-chess-player-doesn-t-think#comments)
