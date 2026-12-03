---
title: "Li2SAO：面向长程Agent的高效强化学习框架"
source: "京东技术"
category: "技术工程"
score: 80
published: "2026-12-03T20:35:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247503435&idx=1&sn=aceb8dad8eff1a34db76067f4c70b832"
tags: ["Li2SAO", "Agent强化学习", "长程训练"]
---

# Li2SAO：面向长程Agent的高效强化学习框架

京东技术介绍 Li2SAO 框架：先多次采样再切换单轨迹训练，缓解长尾等待，训练时间省近一半。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247503435&idx=1&sn=aceb8dad8eff1a34db76067f4c70b832)

## 内容

原创 云科技 郑少强 2026-12-03 20:35 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15445b15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FBdwSyGJqvPoXcL07ibTEcKPLVTwibBcVjJibVX9ETOrTxETbicRxNMibokP4YLu89qdEHG1nicFRO1JDrectkMlLXKicIAQr33X6HKFYjRibgdUXIbw%2F0%3Fwx_fmt%3Djpeg)

Agent 训练的瓶颈在等待，不在算力。先让模型多答几遍学会比较，等 Critic 成熟再切成一答即训——这套 Li2SAO 让数学推理、工具调用、Code Agent 全面领先，训练时间还省了近一半，欢迎阅读交流。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdb392ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FRQv8vncPm1VGIowNzKq9Hf9LD0xJmCPWgFpiaViasQCs1zJPHEt1kVAEXSWXDnycKVoM1Q6J3bQmsGFM5fOpKLlg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**一、背景**

在早期的LLM训练任务，它更像一个标准化的考试：模型读取题目，生成推理过程，并给出最终答案。**如今，Agent任务正逐渐接近真实工作场景：模型不仅要调用工具、解析返回结果，还要根据环境反馈动态调整计划，甚至进入代码仓库编辑文件、运行测试。**因此，一条训练样本不再是静态的文本序列，而是由多轮决策、工具调用和环境交互构成的长轨迹。

这些都为模型能力的提升打开了更大的空间，也给训练系统带来了日益突出的效率瓶颈：**轨迹越长，长度和执行耗时的差异越大，传统的成组采样受到“长尾效应”的影响就越明显——整个Batch推理结果不得不等待最慢的那条轨迹完成。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49fda6a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPpoupZMJiaiaLYRtW0JKyzNPOglJVvWxJ23SNLfGI0Mw8bpjoevfjuMibxicvVOM9mhtE6zy2kucHeibGxCqkEdJdQZVCAYI0aSOR1k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**如果把训练完全改成“每个问题只采一条轨迹，谁先完成就先训练”，等待问题确实会缓解，但新的问题随之出现：单轨迹训练通常依赖 Critic，也就是价值模型。**一个未经预训练的 Critic 在训练初期几乎不会判断过程好坏，它给出的噪声可能直接影响策略模型更新。****

**二、Agentic RL长程任务训练的弊端**

在强化学习中，模型通常先针对一个Prompt生成完整回答，奖励系统再根据答案正确性、测试结果或环境反馈给出回报结果，训练器利用这些回报更新模型。对于工具型 Agent，轨迹中还会出现“模型生成—环境执行—返回观察—模型继续决策”的循环。**Code Agent 更极端：它可能先浏览仓库，再定位文件、修改代码、运行测试；失败后继续排查，整个过程持续几十甚至几百轮。**这会带来三个相互关联的问题：

* 长尾时延：同一批任务中，有的轨迹很快失败，有的迅速完成，也有少数轨迹不断调用工具，耗时远超平均值。**只要训练必须等待一个完整批次，短任务就会陪着最长任务一起空等。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4264edc3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPqTQM7HsR7Obiaa8n7Y0lOexFnbXDmhvWGfk7zvXCNENuDNFyCYghXMxdzEHrUuFklK38apJQmia2OGDZrHrrJYGHyf7Q9OYDqLU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

* **计算资源失衡**：Rollout GPU 负责生成轨迹，训练 GPU 负责更新模型。如果数据迟迟凑不齐，训练 GPU 会出现空窗；如果训练赶不上生成，另一侧又会积压样本。**模型越大、轨迹越长，这种等待的成本越高。**

##

* **样本陈旧**：异步训练系统中，模型参数随着训练在不断更新。一条轨迹生成得越早、等待得越久，它与当前策略的距离就可能越大。**训练仍能通过重要性采样等技术控制偏差，但数据过旧通常会造成训练崩溃，增加优化难度。**

##

**三、GRPO在长程异步训练的问题**

GRPO 是当前大模型强化学习中常见的方法。**它不单独训练Critic价值模型，而是让模型对同一道题生成多个回答，再根据这些回答的相对表现构造学习信号。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=63a1b474&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPoyWAmlLiaqURkRFIdsjAQBR23GjibQJ2ds3JcCkTNPNMpia8GordwpQZQOJRR1fI7rxUfefjuEMuFEegRx35phyNY6icGFm75vMkw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

假设一道题采样 8 次，其中 2 次成功、6 次失败。GRPO 会先计算这一组回答的平均奖励，再观察每条回答相对平均水平高还是低。成功回答获得正优势，失败回答获得负优势。简化后可以写成：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82c8bca5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPrK8qDP25YcZhv6I2dibb6Zn8MrQibd1icUWS4N08oG29EDoNDuJ2LvtWIr1ibfpggqtWTZW94yS8nEcxCw2MvsYQj0rSgOHiaQyLCU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

它的价值非常直接：不必提前拥有一个可靠的Critic，仅凭同题答案之间的比较，就能得到相对稳定的策略更新方向。问题也来自“比较”本身，只要8条回答中还有一条没有约束，这一组的均值、方差和相对优势就无法最终确定。前7条轨迹即使早已生成完成，也不能立即进入训练。

同时，GRPO 通常把同一个序列级优势分配给回答中的全部模型Token。对于一次性数学解答，这种处理可能已经够用；**对于多轮 Agent，它很难区分到底是哪一步带来了成功或失败。**

例如，一个Code Agent 最终没有修复问题，可能是最初定位错误，也可能是中间一次工具调用失败，还可能只是最后修改了错误文件。**整条轨迹只有一个共同信号，无法细致回答“应该强化哪一步、抑制哪一步”。这就是长程任务中的信用分配问题。**

**四、智谱单轨迹异步训练：SAO**

SAO是Single-Rollout Asynchronous Optimization。它由智谱和清华大学研究团队提出，SAO被实际用于开源模型 GLM-5.2 和 GLM-5.3（750B-A40B）的 Agentic 强化学习训练，论文报告了它在数学推理、代码修复和模拟在线学习等任务上的结果。**不过，智谱虽然公开了SAO，但完整的训练方案并未开源，原论文并没有提供官方代码仓库。**

##### **4.1 SAO训练框架**

SAO面向的是长程Agent训练，**他认为，在GRPO训练过程中，多问题虽然能提供稳定的组相对信号，却与异步系统存在结构性冲突：只要同组还有一条轨迹没有完成，其余轨迹就不能计算最终优势。**

因此，SAO首先把每个Prompt的采样数量降为 1，没有Prompt Group，也就不需要等待同题结果。一条轨迹完成后即可进入训练队列，这就是Single Rollout的基本含义。为了让生成和训练进一步重叠，SAO所处的异步流水线还采用**In-Flight Weight Update**。Rollout worker在轨迹尚未结束时可以接收更新后的模型权重，继续完成剩余生成，而不必丢弃已经生成的Token。**这样可以提高资源利用率，但也意味着同一条轨迹可能跨越多个策略版本：开头由旧模型生成，后半段由较新的模型生成。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=278b4a4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPqjeKDtyK8Ge1BIbV3v5ZwMfNicQcnVH9PS14eKjPbOao4Pulwc0doB02j27CYlFQBTkoX3hV3Tfb3PJO6uRX8GM1W1STtp8zkc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

##### **4.2 SAO-DIS策略**

SAO使用双侧Token级重要性采样与截断机制，Direct Double-Sided Importance Sampling：**训练时比较Token在生成策略和当前策略下的概率，处于可信区间内的Token才进入策略梯度，偏差过大的token被屏蔽。**虽然这种方式无法消除全部偏移，但能减少极端陈旧样本对更新的干扰。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f2f46c4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPoBqxBicTszXbf84vaiaiaiaOLnAaxllYoGvPNLzqFIRzVYZHXSRpGVnoGm8qMW8YVa8ic7FjPibOriavicTeLyRhliaY1jnlTJz6Ijrsr0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=78a35610&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPoUYPDg7G39lgldl3RicURjpIJfFcW5hvMaz7lAJCrtlalj5BY8HWJSibFH819ibqddj9Y9vmMGMcLrFWspzn7NyaF6UJPcY1xzso%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a4bd74b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPrp0XB82oJ9T425vyF1GLy0gGt0Am3I2AibNwjYFiaBkG1reF5Q9XHickSF71rZvZ6DicGLPndYXo9ZLRIw5Y5JAugFat7ZXhz74R0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

##### **4.3 SAO-GAE策略**

GRPO通常将序列级优势分配给整条回答。那对于夹杂工具调用或者环境反馈的Agent轨迹来说，**SAO只在模型生成的动作Token之间计算并递推优势，它会跳过Python、沙箱等环境返回的Observation。**这样既能更细粒度地衡量不同决策对最终结果的贡献，也能避免将不可控的环境输出纳入价值估计和模型优化的过程中。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=169c3b54&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPq6y0KItibMtrLEVVM918hFw1stbKRz15YDBibNnDqwgt50EEb3icREW2ytSCwCo4e6ITWktXaFsaCLDpoXOzETEkxLpkJuHZpDwE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**五、LiSAO：轻量复现SAO**

**虽然SAO开源了方案，但没有做实际代码的开源，所以我们基于开源的Slime RL框架搭建了与SAO同类的 In-flight 异步训练流水线，并将这套轻量复现称为：LiSAO。**这里的“轻量”并不是删减 SAO 的核心优化逻辑，而是移除了公开条件下无法直接获得的规模化价值预训练：LiSAO仍采用 Single Rollout，每个Prompt 只生成一条轨迹，使用DIS修正异步采样策略与当前训练策略之间的偏移。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5348ac01&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FBdwSyGJqvPrcdAjeFrk2NAibPcZ4DxCOH7bZhuBfeRT7GsK5cAkibb1VOQIFTTquDZ2dtInYUHMHaptTMXSDgXSlTk266wUXYYic1NqZiaf353w%2F640%3Fwx_fmt%3Djpeg)

在ReTool等工具任务中，通过Skip-Observation GAE跳过环境返回内容，只在模型实际生成和决策的位置计算优势。这样，LiSAO就成为一个更透明的对照基线：它保留了SAO的单轨迹异步更新机制，让Critic从普通策略模型的起点开始学习。

**5.1 LiSAO设计方案：**

**LiSAO中的 Actor 与 Critic 是两套职责不同、参数彼此独立的网络。****Actor负责生成估计并接受策略梯度更新；Critic则保留策略模型的主体结构，从与Actor相同的策略Checkpoint初始化，再将原有语言模型输出层替换为标量 Value Head，用来估计“从当前状态继续执行，最终能够获得多少回报”。**因此，它并不是在Actor上临时增加一个价值头，也不是从随机参数重新训练整个价值模型，而是复用策略模型已经有的语言理解与推理表示，为后续GAE提供当前状态价值估计。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5bb8b2d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPoVzS6fmr3gVvsIqOoz0kg0wJH0CwtZuBXaBPz2HRCkIj4bhVZujlvl02L2uMBodjdqucZKO7lJxiarkcCbico40vBf7eCHICPcw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**在Critic的参数更新上，LiSAO冻结Self-attention，只训练MLP Blocks和标量Value Head。**这个选择不只是为了减少训练开销，更重要的是沿用了SAO消融实验验证过的配置：**冻结注意力可以约束价值模型学习对已有表示的扰动，对Critic优化起到了正则化作用**；相比之下，全参数价值训练会产生更大的梯度，并带来更低的价值预测准确率。

训练开始后，LiSAO先固定Actor，用前10个 Rollout Step 单独训练Critic；随后每个Batch更新 Actor 1次、Critic 2次。**这样的设计降低了价值模型学习的启动难度，但仍然存在一个问题，就是它无法替代SAO的规模化价值预训练，所以Critic的冷启动问题是我们重点要考虑的地方。**

**5.2 LiSAO实验结果：**

**我们设置了两类实验，在单轮数学推理和多轮工具调用上，结果如下：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fdc84a8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPrHHhDYrK6Gdic6xtveXjLLuOJfzPZftjmGauTFh9Ao8pIKOtQcLRWHZlGLawA1p1a5xwZDvXAHVUiaIwqjh14u1QUovSYFOA3hI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**从结果上来看：GRPO在单轮推理上整体更强，而LiSAO在多轮工具任务的后期逐渐追上并赶超GRPO。**这得到一个非常有意思的结论：**Single Rollout 与 Token 级信用分配确实更适合长程任务交互，但LiSAO在两类任务的早期都明显落后。**

**5.3 Critic冷启问题：**

Critic的任务，是根据当前状态估计未来能获得多少回报。训练开始的时候，大部分中间 Token 的即时奖励为零，GAE主要依赖前后两个状态的价值来更新。如果这两个预测都不准确，误差就会沿轨迹累积，并直接进入Actor的更新信号。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=816195ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPrSOunSDkx0qXA7WRHFXZqc4pXftj4wqBAPJWhoQ7XMHtXfOoGib2SPbwEjUziaxUyic4VTWn9QntjDtq94NveNYJMJUPPLFBqeNI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

LiSAO 先进行了10步 Critic Warmup，但当 Actor 开始更新的时候，Critic的Explained Variance在单轮推理上仍为：-3.0，在ReTool上约为：-5.0。这意味着在Actor开始训练的时候，Critic给出的价值判断仍然非常不稳定。GAE又会根据这些价值预测计算Actor的更新信号，因此错误可能进一步传递给Actor。ReTool的EV更低，说明在多轮工具任务中的Critic冷启动问题会更严重，**所以短暂的Warmup并没有真正解决冷启动的问题。**

从训练结果上来看，单轮推理中GRPO在第100步和第200步的平均 Pass@1 分别领先LiSAO 9.9和11.1个百分点；在多轮工具调用里面，LiSAO在第100步落后6.0个百分点，但随着Critic的Explained Variance转正并继续上升，到第500步反而领先1.4个百分点。

**从LiSAO的实验结果来看：GRPO和LiSAO各有更擅长的训练阶段：GRPO不依赖Critic，早期的学习信号更加可靠；LiSAO减少了组内等待，并能在Critic成熟后更准确地判断每个推理步骤对最终结果的贡献。**

**由此，我们有了一个新的Idea，就是让两类方法在各自更擅长的阶段工作：能否先用组内相对信号帮助Actor学习，同时把Critic训练起来，等Critic真正具备判断能力后，再切换到单轨迹异步优化。**

**六、Li2SAO核心设计**

基于LiSAO的实践经验，我们进一步探索兼顾成本效率与收敛速度的训练方式，并形成分阶段的训练方案：**先培养比较能力，再建立独立判断能力。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa4f3b5f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPpbcc62xiaQamiaTxwBAXHqycBwARJRCDUicRyicM3Q50fH0RTJ2zwpDgInOOicFlA5LwyTJ0JAO0Xghd6apP6ickxTGqEhzc08zUKpk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

##### **Step1：培养比较能力**

**在Bootstrap阶段，每个Prompt仍然生成多个回答。Actor使用组相对优势更新，因此早期策略训练不依赖尚未成熟的Critic；同时，Critic也观察同一道题的成功和失败过程，学习区分哪些轨迹更接近成功。**可以分为以下几步：

* 每个Prompt采样8条回答，以组内结果构造比较信号；
* Actor使用Group-Relative Advantage，避免初始Critic误差干扰策略更新；
* Critic使用中心化回报、分歧掩码和终止状态排序进行联合监督；
* Actor和Critic从首步共同更新，不设置单独的Critic Warmup。

##### **Step2：建立独立判断能力**

**当Critic对回报差异的解释能力，以及区分成功与失败轨迹的能力持续达到预设标准后，训练系统将进行一次阶段性切换。****切换后，每个Prompt只生成一条轨迹，Actor根据单轨迹GAE进行更新，Critic转而预测轨迹的绝对回报。**因此，系统既能减少成组采样带来的等待，也能更准确地判断不同推理步骤对最终结果的影响。可以分为以下几步：

* Critic满足就绪条件后，单向切换至每个Prompt一条轨迹；
* Actor改用GAE，Critic恢复拟合Absolute Return；
* 每批保持 B=128条轨迹，Prompt数量由16增至128；
* 保留DIS、In-flight同步和Skip-observation GAE。

**这里的“先多答、后一答”并不意味着后期每步训练的数据量变少。**主实验每步始终使用 128 条轨迹：前期是 16 个 prompt × 每题 8 条回答，后期是 128 个 prompt × 每题 1 条回答。变化的是轨迹如何组织，以及每一步覆盖多少不同问题。

从直觉上来看，Li2SAO很像一个新评审员的培养过程。刚开始的时候，不要求它直接给每份答案打出准确的绝对分数，而是把同一道题的多份成功和失败答案放在一起，让它先学会“哪份更好”。等相对判断足够稳定，再让它独立评估每一条新过程数据。真正决定这套方案能否成立的，是Bootstrap阶段如何训练Critic，以及系统如何判断它已经可以接手。

##### **1、组相对优势，规避冷Critic噪声**

在 Bootstrap 阶段，Actor 使用与 GRPO 同类的组相对优势。成功回答相对组均值获得正信号，失败回答获得负信号，这个信号被分配到回答中的模型生成Token。这意味着 Actor 和 Critic 从第一步就可以同时训练，但 Actor 的更新方向不必由冷 Critic 决定。**LiSAO 需要先进行Critic-Only Warmup，Li2SAO则用组内比较充当更可靠的早期支架。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bda20e48&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPqftdE2xVbyovicFpsVQ74d9IvU718XQP0oeEsFoBxdM3Kgu7GrgibJAAJiaDgQwdbtxr0vPP2YcHpb4xXys0uCjWxxlz1U166pp4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

##### **2、Critic 学习组内差异**

如果直接让Critic拟合绝对奖励，它很容易先学到“这道题总体难不难”。例如某道题 8 次采样只有 2 次成功，预测 0.25 就能解释一部分平均结果，但这并不能说明 Critic 已经知道为什么两条轨迹成功、六条失败。

Li2SAO 为 Critic 使用组中心化回报：

**Critic 目标 = 轨迹回报 − 该题组平均奖励**

仍以 2 次成功、6 次失败为例，组均值是 0.25。如果成功奖励是：1，失败奖励是：0。成功轨迹的中心化结果是：0.75，失败轨迹是：-0.25。这样一来，题目本身的平均难度被减掉了，Critic不能再靠统一预测0.25完成任务，而必须进一步区分：**同一道题中，哪些推理过程高于平均水平，哪些低于平均水平。**

全成功或全失败的组没有可比较的信息，因此残差 Critic 监督会排除这类组。这也揭示了方法的一个适用条件：训练数据和当前策略需要产生足够多的“混合组”。如果模型对绝大多数题永远全对或全错，组内差异监督会变得稀缺。

##### **3、聚焦有效监督信号**

同一道题的成功轨迹和失败轨迹，在前半段往往包含大量相同或高度相似的内容。如果从第一个Token 开始，就分别用成功和失败结果训练Critic，那么这些尚未出现差异的相同位置，会同时收到相互矛盾的监督信号。**Li2SAO使用Divergence Mask屏蔽这部分共享前缀，只在两条轨迹开始分化后训练Critic，使其重点学习真正影响最终成败的推理和决策步骤。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b183406b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPoAsMYPA4rthFp2JQdA1aFjnKiaMD959aibXk12ClBXU6ictHosNPrN4V35sAB9enzps5lY42ffGE1moqianzrIib8Doiaa85dzgrrhg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

除了让Critic拟合具体的回报结果，**Li2SAO还加入了Ranking Loss（终点排序损失）。对于同一道题，成功轨迹在末端的价值预测应该高于失败轨迹，并且两者之间至少保持一定差距，也就是Margin。****回归损失关注“预测值与训练目标相差多少”，排序损失则更直接地检查“Critic能否正确区分成功与失败”。两种损失结合，可以帮助Critic在训练早期建立更清晰的价值判断。**

从理论上看，这种设计与前后两个训练阶段的目标是一致的。在二元奖励和理想采样条件下，组相对优势会推动Actor提高生成成功答案的概率；组中心化回报虽然改变了监督值的大小，但仍保留了轨迹之间的相对优劣关系。因此，Critic可以先通过组内比较学会判断“哪条轨迹更可能成功”。当它逐渐接近真实价值函数后，再使用单轨迹GAE，也能继续推动Actor朝着提高成功概率的方向更新。

不过，这一分析主要用于解释方法为什么合理，并不构成对完整异步训练过程的收敛证明。实际训练还会受到策略滞后、重要性采样、Clipping、优势归一化和有限样本误差等因素影响，最终效果仍需通过实验来进行验证。

##### **4、双指标判断切换**

**LiSAO不按照固定训练步数切换，而是通过两项指标动态判断Critic是否具备基本的价值判断能力。**

**第一项是 Residual Explained Variance（残差解释方差）：**用于衡量 Critic 能否解释同一组内不同轨迹的回报差异。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=846e29e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPpYj6CSicTicpelDCaKhFPnuza0s5w0Gb9rsr1ezkJtDP39JrYrK5X6DbwtJcraIxQJugjQStmYa6V3x0NAgQnVUDpOQ9mkkh7OM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

****第二项是 Ranking Accuracy（排序准确率）**：用于衡量 Critic 能否将同一道题的成功轨迹排在失败轨迹之前。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=10b56635&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPohd1SmpiaszRsWgPiaTBYtnqibibIABNOQfAQPWjRYrg5j4zxrMuA0icExZpL1M1kNK14ibJlpIqcT2YEL3RqSicc7Jl4iaglkMDYnGhc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

为避免单个批次的随机波动干扰判断，系统会对这两项指标进行 EMA 平滑。切换只发生一次，之后不会退回组采样阶段，避免训练模式反复变化。需要注意，这些指标只说明 Critic 已具备基本判断能力，并不代表它已经完全成熟。

##### **5、切换如何安全落地**

Li2SAO在进行切换的时候，不只是把Group Size从8改成1。切换前后，采样方式、Actor 的优势计算以及 Critic 的训练目标都会发生变化：

* **切换前：**每个 Prompt 生成8条轨迹，Actor 使用组相对优势，Critic 学习组内相对回报；
* 切换后：每个 Prompt 只生成1条轨迹，Actor 使用单轨迹 GAE，Critic 转而学习绝对回报。

**真正的难点在于，Li2SAO 运行在异步训练系统中。训练器处理当前批次时，Rollout Worker 通常已经在生成下一批数据。当 Critic 达到切换条件时，系统中可能还存在使用旧配置生成的在途任务和缓存数据。**如果此时立即切换，就可能出现数据与算法不匹配：样本按照每题 8 条轨迹生成，却被单轨迹 GAE 处理；或者同一个训练批次同时包含组采样和单轨迹样本。这样不仅会破坏组内统计关系，也会让Actor和Critic收到含义不一致的训练信号。

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8aaaa4a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FBdwSyGJqvPpHXg7ybT8b2ror0zMm0KHgQpr8salempH0QiasiaYSky2dYbjJTBS7Zjv5A2mRd5ZaHvoicnm3XMXN0dWPm3S1ByNIbHDqROxdpg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**为避免这个问题，Li2SAO 采用了一套完整的切换流程：**

1.**完成当前在途任务**：Critic 达到切换条件后，系统不会立刻修改采样配置，而是等待已经发出的组采样任务完成。

2.**按旧阶段处理最后一批数据**：这批数据仍按照真实的分组结构训练：Actor 使用组相对优势，Critic 使用组中心化回报和排序监督。

3.**清理旧配置的残留数据**：Rollout Worker 中尚未进入训练的完整轨迹、未完成轨迹和待处理缓存都会被清理，避免它们进入新阶段。

4.**统一安装新配置**：系统将采样方式从“16 个 Prompt × 每题 8 条轨迹”切换为“128 个 Prompt × 每题 1 条轨迹”。每个批次仍包含128条轨迹，但覆盖的 Prompt 数量由16个增加到128个。

5.**从下一批开始使用新训练逻辑**：此后的数据统一使用单轨迹 GAE 更新 Actor，Critic 也从学习组内相对回报切换为预测绝对回报。

这套流程保证了一个关键原则：**每个训练批次只能属于一个阶段，使用一种采样结构和一套训练逻辑。**旧阶段的数据按旧方法处理，新阶段的数据按新方法处理，两者不会混在同一次参数更新中。切换完成后，系统不会再退回组采样阶段。这样的单向切换既能避免训练模式在阈值附近反复变化，也让后续异步流水线保持稳定。此后，一条轨迹生成完成便可以进入训练，不再需要等待同组中的其他回答，从而减少组内等待和样本滞后。

* ##### **实验结果与效率：**

本次实验使用 Qwen3-4B，在 DAPO-Math-17K 上训练 500 步，每步采集 128 条轨迹，上下文长度为 32K。实验覆盖两类任务：

* **单轮数学推理**：模型直接生成完整解答；
* ReTool 工具任务：模型可以调用工具，并根据工具返回结果继续推理。

评估使用 AIME 2024、2025 和 2026。每道题采样 16 次，并报告三年平均 Pass@k。其中，Pass@1 反映单次回答的成功率；Pass@16 则观察模型尝试 16 次时，能否至少找到一次正确答案。

**a. 早期表现：**

第100步时，Li2SAO 在单轮推理上的平均 Pass@1 达到**42.5%**，比 LiSAO 高17.3个百分点，比 GRPO 高7.4个百分点；ReTool 上达到**52.2%**，分别领先6.8和0.8个百分点。

此时 Critic 尚未完全成熟，Li2SAO 通过组相对优势更新 Actor，避免了不准确的价值预测干扰训练。切换到单轨迹阶段后，这部分优势依然得到保留。

**b. 最终结果：**

训练500步后：**Li2SAO 在两类任务的全部平均 Pass@k 指标上都取得了最好结果。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6a74a8f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPqnv456DYJwPwtibePJkZGFwmYX2U5ycX3NGGpgClACAo0Haxg0lAaDRMSSzInhYQSTOGnBd5ttn8ml7A0vCUcmeRD1SkpwkobI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

* ##### **消融实验：**

去掉组中心化残差目标或终点排序损失后，两类任务的最终结果都会下降。这说明 Critic 不仅要拟合回报数值，还要学会识别同一道题中哪些轨迹更有可能成功，才能在切换后稳定接手 Actor 的优势估计。

* ##### **训练效率：**

从训练效率上来分析，在相同的8张 A800 GPU 上，完成500步训练：

* 单轮推理由51.5小时缩短至28.9小时，减少**43.9%；**
* **ReTool 由48.7小时缩短至33.1小时，减少****32.0%。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef900143&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FBdwSyGJqvPrYRslJYiavWe1BibJTe9arSg47AVs0Jibgk8cKSlyfice2hknkK0PjJx7dINibQ9DaDxmJMzI1ezO2mGpHxFhfOdVc0HdkHQEiaOVDA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**Li2SAO 前期在回答较短时使用组采样，后期切换为每题一条轨迹。这样既保留了稳定的启动过程，也减少了长轨迹阶段的组内等待和样本滞后。**

* ##### **Code Agent：**

我们基于现有的实验环境，在开源的OpenHands框架上验证了软件工程任务，模型需要进入代码仓库、定位问题、修改代码并运行测试，训练数据来自 SWE-Gym 和 SWE-smith，最终在 SWE-bench Verified 的500个实例上评估。

**Li2SAO 在两种模型上都取得了最高的 resolved rate：**

* Qwen3-30B-A3B-Instruct：**27.2%**
* **Qwen3-Coder-30B-A3B：****54.2%**

Code任务的轨迹更长，生成时间差异也更明显，因此更容易受到组内等待和样本滞后的影响。这组结果说明，Li2SAO 的阶段式训练思路不仅适用于数学推理，也可以扩展到需要多轮工具交互的Code Agent。

**七、未来展望**

**Li2SAO 的核心价值，在于解决了单轨迹异步强化学习中的 Critic 冷启动问题。它先利用组相对优势稳定训练 Actor，同时让 Critic 学会区分轨迹优劣；待 Critic 具备基本判断能力后，再切换到单轨迹 GAE。**

这种设计兼顾了两个阶段的优势：**前期不受冷 Critic 干扰，后期减少组内等待，并能更准确地判断不同推理步骤对最终结果的影响。**实验显示，Li2SAO 在数学推理、工具调用和Code Agent 任务上均取得了更好的结果，同时显著缩短了训练时间。

同时，Li2SAO 提供了一种通用思路：**当训练依赖的辅助能力尚未成熟时，先用更可靠的信号完成启动，再将优化过程平稳交给效率更高、信息更细的训练方式。**对于轨迹长、耗时差异大且缺少预训练价值模型的 Agent 强化学习任务，这是一条具有实际参考价值的技术路径。

**Arxiv地址：**<https://arxiv.org/pdf/2610.40726v2>

推荐阅读

[前线报道｜京东零售 XR 团队拿下稀疏视角重建国际顶赛冠军](https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247503404&idx=1&sn=92c81285b5afeca1f2b886e59931d472&scene=21#wechat_redirect)

[为什么你的模型“答得对，却做不好”？——从模型机理到Agent落地](https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247503353&idx=1&sn=8698c2dc6e86aabcaf83cb66f5c8603f&scene=21#wechat_redirect)

[Jev：当 AI 不再"写答案"，而是直接做决策](https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247503159&idx=1&sn=88911d11c4ac9a6d867fe00474149110&scene=21#wechat_redirect)

[从代码托管到 AI 能力底座：京东代码库的转型](https://mp.weixin.qq.com/s?__biz=MzU1MzE2NzIzMg==&mid=2247502469&idx=1&sn=f4f3a9ce97561612a1dbebe59ab3986a&scene=21#wechat_redirect)

**关注我们**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=eae03c45&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1MzE2NzIzMg%3D%3D%26mid%3D2247503435%26idx%3D1%26sn%3Daceb8dad8eff1a34db76067f4c70b832)
