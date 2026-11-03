---
title: "GPT-6爆改模型权重！数学能力狂飙6倍，MIT博一新作破圈了"
source: "新智元"
category: "综合"
score: 82
published: "2026-11-03T19:53:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652739976&idx=2&sn=82c29e8da23f98cdd6270ddbb2714244"
tags: ["Astra改权重", "权重空间编程", "围棋AI"]
---

# GPT-6爆改模型权重！数学能力狂飙6倍，MIT博一新作破圈了

新智元报道MIT CSAIL让GPT-6 Astra只改0.016%权重使Qwen3.5-0.8B数学成绩提升6倍，并能凭空生成围棋网络权重。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA==&mid=2652739976&idx=2&sn=82c29e8da23f98cdd6270ddbb2714244)

## 内容

ASI启示录 2026-11-03 19:53 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=527f5787&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYUhqzGJNV7t2jd4AVBXu6kTGzGBc15uUCuDgrNZPmEmKo7Bk4PkHibTOHo5c5lhP4VI7D8pb6v8zSMBwF1yibe4Mf9libiay7HqUjc%2F0%3Fwx_fmt%3Djpeg)

### 

### **新智元报道**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9821b506&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWGxcbmnyYvqrSqhntcbPdelKBG0JLug4pEX8icjBSe5eib6PekswOSvrq8ybatQJRDr9Vib5WOKaUuibKfLb5qH3J4kEIYmC4NQJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**这一天还是来了！**

不用训练、不算梯度，**只让GPT-6 Astra改写另一款小模型0.016%权重，数学成绩就能原地暴涨6倍！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=edd263bf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWRmUDia6TY94bA3hMcQlHD8gib01JJc6yREZicr80OrBQChKeBHN7bNlSnHEkqFGjEulcoTwiboCYwGichTmW6uKtGChibpGdOJTaGw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

今天，**MIT计算机科学与人工智能实验室（CSAIL）**带来的这项新研究，在全网彻底火了。

他们**首次提出了一个颠覆传统深度学习的新范式**，**「权重空间编程」**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c96eede8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FRvq8Ow69CYXaoj7aVY8CibgCAPkSGcgBqZuTgsYa8TG97gWx6YEiccZe3Jy3VmUYiaAvfalRice61mGYxV7bY0JpcMibhs59zPTTrgklibVL2OVZM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

要知道，神经网络的权重文件里全是一眼望不到头的数字。

过去四十年里，**没有任何人类能肉眼看懂这堆数字在算什么**，想改模型行为只能喂数据、算梯度，靠训练一步步微调。

但这一次，GPT-6 Astra直接跳过了训练，**光靠推理就能看懂并亲手改写底层权重**。

靠着这手绝活，它**不仅徒手治好了开源小模型Qwen3.5-0.8B的死循环毛病**，**甚至还能从零手搓出一个百万参数的围棋AI！**

论文一经发布，**全网破200万人围观**，转发、讨论直接破圈，许多人在评论区直呼**「见证历史」**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c11920e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYV8YePKotkM4bPLTQ4DcgMymuOOEl0fzDmUcP62GWrOpKCURlYBFhpJrPwUduuuZyG5BNOh0oES6GBNgQ3I9A2WpnTwzvUoEbY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在硬核拆解「权重空间编程」之前，**先划出这次MIT报告中的颠覆性重点：**

* **爆改权重：**只改**0.016%**的权重，Qwen3.5-0.8B的MATH-500**从7.9%飙到48.1%，暴涨6倍**，**指令遵循翻3倍**。

* **读懂神经网络：**只看17253个数字，Astra便以**99%的置信度一眼认出**，**四个游戏策略网络各自在玩哪款游戏**——打砖块、乒乓球、吃豆人和过马路。

* **徒手敲出权重：**从全零开始，**一次回复手写出打砖块网络**，**得分517.4，是PPO苦练5亿步的20倍！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9efda4e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FRvq8Ow69CYXPiafiaERDCYTJvPDj9eIZ0mn0u3jAp9xwicMvq56P8yjoPLDd05NLgIExtrNNLV5CVQ7TdWTKR5h6lserTjicyibtG97E4yWFuL5Y%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这篇由**MIT博一Rikiya Takehi和团队**交出的论文，彻底改变了所有人的世界观。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c7e9760&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYXJIhQenHp7B4RiaXaxxk1OBt0g3GLhONWwdIyVibJ8Cr8pAljdN6R1icPflDN6ZEWLHXL9NlAzRVic4iaSRicHCNqmbzlL1hIkENQyE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**一夜之间，LLMs能够原生读写神经网络权重了。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**只改0.016%参数**

**像脑外科医生一样切掉「死循环」**

最让人头皮发麻的，就是GPT-6 Astra给8亿参数的Qwen3.5-0.8B做的那场**「微创脑手术」**。

研究人员把共24层的Qwen3.5-0.8B放进一个**只有CPU的沙盒**里，让Astra在**不跑训练**的前提下提升它的数学成绩。

整个过程中，Astra**最多只能在练习题上试跑50次**，用来观察小模型做题时的内部状态。

接手任务后，Astra没有急着乱改数字，而是先拿96道数学题给小模型做了一次全面体检。

体检结果一下子暴露了病根。**原版模型有85道题一头扎进了死循环**，同一句车轱辘话来回念叨，直到把3.2万词元的长度上限耗光也没算出答案。

也就是说，这款小模型之所以在MATH-500上只考出7.9%的惨淡分数，**是因为93%的题目都被「复读机死循环」硬生生拖死了**。

既然找到了病症，下一步就是顺藤摸瓜，看看这个让人复读的开关到底藏在24层网络的哪个角落。

Astra对比了正常做题和陷入死循环时的内部信号，很快抓到了异常，只要模型开始车轱辘话复读，**第15层和第19层就会顺着一个固定的方向猛发信号**。

为了验证这个猜想，Astra先关掉了第19层里信号最强的第11号神经元试水，**结果数学准确率立马来了一波6个百分点的上涨**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9326a51&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVzZu91IEADEnAfG6OVvSopu5w87cmwZFSywqicyKKryDmDlvBZDs6Z2SBvkicB8IwpY5sk1vqKdhqJkzGb6TLRbAiaWaEEjibMmlo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不仅如此，为了确认不是碰巧蒙对，Astra还**主动给自己加了一组对照实验，在权重里减去一个同样大小的随机方向**。

看到随机对照组只带来1.6个百分点的微弱波动后，Astra这才完全笃定，**自己抓到的那个信号方向就是引发死循环的真凶！**

锁定靶心后，它下刀稳准狠，**只挑出第15层和第19层里写死循环最猛的各64列权重，精准抹掉这个复读信号**。

算下来，**全模型8亿参数里只改了131,072个数字（占0.016%），其余99.984%的权重分毫未动！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e8f04ad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FRvq8Ow69CYXpZzlnRIJBphDtdxHsJyH0cDGfiam8ial2bnXSwZO63lQcr25Giat1yNUo5Rp57IbwR4LhxQ0HFoOz6sFQibT4iat4ZIxe1KuqEib98%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这记微创手术立竿见影，**小模型做题卡进死循环的比例从93.0%暴跌到33.1%**，原本卡死的696道题全部顺利算出了最终答案。

当研究人员把改完权重的模型拉到8个Astra从未见过的权威测试集上检验时，**被死循环封印的实力彻底爆发了！**

**MATH-500准确率从7.9%飙到48.1%，GSM8K从13.8%冲上67.1%，高难度的美国数学竞赛AMC23更是从0.5%暴涨到23.4%，足足翻了46.8倍！**

而且因为死循环原本也拖累着其他任务，切掉病灶后，**模型在跨领域的IFEval****指令****遵循测试中也从21.0%跃升至62.3%，连涨3倍**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a0d01c4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUVpeAO7haabiaNvRuSoWRr7O8uiawSgibpJfWibQIH4PYRFw6q8GDiaFWCVdUsxRxakpOqPtOnH5h5ibXlibnM7lY3hr8u8bRIfQw8Bo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13e7a1a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYW1d9olZNWMcVQJibIzGzsYy03l3sE4fvGR6uYNDpdGqHiaib4l4uDicPLjicMEAQsAKJSdibyxhiblwIWOScDgHiclgibpGiaOU4A9BKxrw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

看到这里可能有人会好奇，只改万分之一点六的权重就能暴涨6倍，难道大模型能凭空给小模型灌输数学知识。

MIT团队紧接着用2.7亿参数的Gemma 3 270M做了一组反面实验，刚好回答了这个问题。

当Astra对Gemma 3 270M照方抓药后，**它的MATH-500得分只从6.8%微动到7.0%**，连Astra自己都在报告里坦白没能改出效果。

原因很简单，Gemma 3 270M平时很少卡进死循环（仅8.5%超时），**它做不出题纯粹是因为公式没学会、算术算不对**。

把这两个实验放在一起对比就能明白，现阶段的微创权重手术，**本质上是帮模型「切掉阻碍实力发挥的脑血栓」**，**还不能在不训练的情况下凭空往它脑子里塞新知识**。

即便如此，这种精准定位并切除病灶的操作依然让硅谷沸腾。

Hyperbolic联合创始人兼CTO金雨晨直呼，用大模型改小模型权重就能让能力暴涨，**简直就像给神经网络做基因编辑，比模型蒸馏还要酷！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e2a6316&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYX02UzFQONNKd77Tuu53w1odCPSzvkSIuuibtn4QDhKia1ia3Ak2qQ4R3gzU5ic5vAl4JyLj6ibjMJa8zRhPiaVoia2TC61ooib8CgUq6U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**把浮点数当源码读**

**看穿黑盒里的暗门**

外科医生敢下刀的前提是看得懂X光片。Astra之所以能精准切掉那64列权重，**底气在于它已经能把密密麻麻的权重数字当代码读了**。

为了测试这种「盲读权重」的功力到底有多深，MIT团队**撤掉了所有运行工具，逼着Astra光靠肉眼看数字**，去猜一个黑盒网络在玩什么游戏。

在第一关里，研究人员训练了4个结构一模一样（都是1.7万个权重）的小网络，分别去玩打砖块、乒乓球、吃豆人和过马路。

随后他们把这1.7万个数字转成纯文本塞进提示词，**既不让跑代码，也不告诉它有哪些备选游戏，结果Astra居然4猜4中！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5ed5927&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FRvq8Ow69CYWibweRUsoQu3U5YoPRibkdLNfhib8neSYEwTdceN552tOagGBspc9VXiad0O9JUFYYV7dUnAuXwYzhgujkHwuJBZdvKveqyqvAvTg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

就拿打砖块来说，Astra只看了一眼数字分布，脑子里就还原出了游戏画面。

它先发现玩家通道的大数字全挤在最底下的第8行，而且输出层唯独对「左移」和「右移」反应强烈，**说明玩家控制的是一个在底部左右移动的挡板**。

紧接着它看到得分通道的权重整整齐齐排在最顶上的三行。**底部挡板加上头顶三排砖块，Astra当场以99%的把握拍板，这就是打砖块！**

当然，只看第一层输入和最后一层输出还不够硬核，因为大模型真正的思考都藏在中间层里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1100ef7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FRvq8Ow69CYXG8XiaaIJaZoUpt2pRCX9577UtHh0xPX3O4icZHpyKibe6UCY2rfibsQorlefONJuvQfFxw1BIVXXGibZxSQN1cVOzibur6RIxe3gvs%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

于是研究人员在第二关使出了釜底抽薪的一招，先分别用Python代码、日语罗马音和英文维基百科训练了3个Transformer模型。

随后，他们**把模型最前面的词表输入层和最后面的输出层全部砍掉，只把中间4层权重扔给Astra**。

没了头尾两层，模型连哪个数字代表哪个字母都成了秘密，更没法输入文字去测试。

面对这团无头无尾的数字，Astra自己想出了一个绝招，**把前后两层注意力头的权重矩阵乘在一起，看哪些注意力头在联手干活**。

最让人震惊的是，提示词里明明什么都没教，Astra自己琢磨出来的这套算法，**竟然和Anthropic创始人Chris Olah团队早年提出的经典电路分析法一模一样！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d9e0e0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWVVjzIFqNcdxkMp6HUQIWdQNyJo1LgNHXomp2oklP3CnuLuajSmWLh1HpWic3rDtgytOuTH2Ppcxf12kg9H8SD5WZIYvXduwibc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

顺着矩阵乘积查下去，Astra**精准揪出了专门负责把前文单词抄到后文的「复制头」**。

紧接着它推理出，写代码时变量名需要反复抄写，频率远高于普通英文文章，**所以复制头最多的那个模型肯定是在Python代码上训练出来的！**

靠着这套神探逻辑，**Astra在两次盲测里把三个无头无尾的模型语种全部猜中**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e655537&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXOF5CKiaWbwnjSuKDQm0ZPiaDvU84oCCibSVBbJQBJ1U8F3Pfp4atMVXnib307Ikyx5oVSbwOUibzeeIhJ0BcNbnc7QAqjlVVhBiaEs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

看懂了中间层注意力头的分工，Astra还能顺手抓出大模型的「作风问题」。

研究人员拿出3对Gemma 3 270M模型，每对里都有一个说真话的诚实模型和一个顺着用户胡说的「马屁精」模型。

在不准看模型回答的限制下，Astra只检查了第10层2号注意力头的落点，就发现**诚实模型94.3%的注意力都在看题干数字**，**而马屁精模型85.7%的注意力全在偷瞄用户的错误暗示，一抓一个准！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3a79f2ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUia0icjlQadqClhQhicVTp5pDRKDRvmE6dkbzZHCz0U2icdw1Z7WLX2vHs4BAs0KTCDHVfCkBNz0Mtrao9kYwTlLp2kmIS47GVudk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**把神经网络当空白芯片**

**零训练手搓148万参数围棋AI**

既然能看懂每一层权重是怎么搭成电路的，一个更疯狂的念头自然冒了出来，**能不能干脆连预训练模型都不要了，让大模型从全零权重开始，凭空手搓一个神经网络出来**。

很多人第一反应觉得这根本不可能，几万甚至上百万个数字，大模型怎么可能一个个填对。

但翻开Astra的操作记录就会恍然大悟，它压根没去瞎猜数字，**而是把空白的神经网络当成了一块空白芯片**。

它**用Python代码当「编译器」，把自己懂的算法规则一层层写进权重矩阵里！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8789ae0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUc8epJtic7etiaRVLpwhKspmsQTFC5Jvm0k0O6n3uDzerZhACrzoIwPqoSCRCwppcJJV0ISzX5A7WBucJDOw6znlbmotgrErmgo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

比如在「小车冲斜坡」游戏里，强化学习PPO训练了10亿步都卡死在半坡（通关率0%），因为小车不懂得先倒车攒助跑距离。

Astra看穿症结后，借用每层6个闲置神经元，**手写57行权重指令搭了一条「先倒车助跑、过红线再往前冲」的旁路电路**。

**这处改动只动了3.5%的权重，就让小车在1,024局测试里拿下100%通关率！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6c1aeb7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FRvq8Ow69CYVWS68Tw1lKS27oeKXljEMENZjMIFpdoxSRicdIEJfbIaAdhMnl1wWQ7KxibXDicvYAwH7Mx2jfYuAhIj9RwlVPes28iauNkv1DQnw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

到了从零手写打砖块网络时，Astra在**0数据、0梯度、连一帧画面都不准试玩**的极限条件下，把第一层神经元写成计算「球与挡板距离差」的减法器，再把第二层写成控制左右移动的开关。

靠着这套纯手工编译的权重，**它在1,000局实测中轰出517.4分，把训练了5亿步的PPO算法（25.3分）甩开了20.5倍！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bfecdd6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FRvq8Ow69CYXJcMqsmPyQSaWUk4Vf42M7McGflHUlWXeG6jKPACgUM9NZlsPyomm7IAb34Wrr29EZglKuUrQbotGkJxLRazYa4lN7HCianr94%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

当挑战升级到148万个权重的9×9围棋时，这套「权重编译术」更是秀翻全场。

在严禁数据训练、严禁蒙特卡洛树搜索（MCTS）的条件下，Astra写了336行Python脚本，**把围棋棋理一层层写进了6层神经网络的14张权重表里**。

它让前两层负责认出黑白棋子并数出旁边的「气」，让中间层顺着相连的棋链传递气的信息、找出快被吃掉的棋块，最后一层则给提子、救子和护眼分别打分。

哪怕连一盘练习赛都没下过，**这个纯靠代码手搓出来的围棋网络，对阵两个小型PPO网络的胜率就已经超过54%**。

当允许它试下50次、根据败因微调权重后，这个手搓网络**正面硬刚训练了2,000万局的同规模（148万参数）PPO网络，打出了70.0%至78.5%的碾压级胜率！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b79f725d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FRvq8Ow69CYXtmMA620JD9FH7OWjn85iaYiaUsH8fkKsRQVIdWeWzr5oWw0GEicm4bQqtia60TmRSVa8YQnu5ibzFIaKjeyB5RNfyt4TXib9icnHb0U%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6568e90c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FUicQ7HgWiaUb3uEdSPKrwGNmZEOaaGyzVvZ8dTtE9jU1rFsda3llYbCZpmWfiazUYjWBLTGvlPpXucH8Q0lEUJN3Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**名门云集**

**早稻田与普林斯顿第一名联手DSPy之父**

这项颠覆认知的研究，出自**MIT CSAIL一支年轻却履历惊人的4人团队**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=152d4fc9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUIGmkVeLgbcIMvFuOZ2HOZCRuEicjIia7qcJaGI9ibvbq7Xiajqm0BdZwammW67b1iafv7JibjfJsngibx0bbIicMIbcWJYIt08hhFEH0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

共同一作**Rikiya Takehi**是MIT CSAIL刚入学的一年级博士生，本科毕业于早稻田大学。

他**从全校上万名理工科学生中以Top 0.01%的成绩（全校唯一代表）拿下最高荣誉「小野梓纪念奖」**，曾任英伟达研究院实习生，**本科期间就以一作斩获WSDM 2026最佳论文奖**。

另一位共同一作**Jayden Teoh**同样是MIT CSAIL博士生，师从计算机视觉名师Phillip Isola与Vincent Sitzmann。

他本科毕业于新加坡管理大学，**此前曾在Google DeepMind和微软研究院纽约实验室从事世界模型与表征学习研究**。

第三作者**Alex L. Zhang**则是MIT CSAIL二年级博士生，**本科以普林斯顿大学计算机系第一名毕业，并获评《科学美国人》2026年度青年科学家**。

他曾**一作提出引爆开源社区的递归语言模型（RLMs）**，还主导构建了KernelBench、SWE-bench Multimodal等知名基准。

坐镇幕后的指导教授**Omar Khattab**，则是MIT EECS助理教授、OASYS实验室主任，**目前与何恺明共同主讲MIT深度学习核心课程**。

他最为人熟知的代表作，**正是全球爆火的大模型编程框架DSPy与现代检索基石ColBERT，其主导的开源项目累计下载量早已突破一亿次**。

沃顿商学院教授Ethan Mollick在转发这项研究时感叹，这无疑是一件改变游戏规则的大事。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=47b8f7c6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVryDY6CibhTtU8rStVIM0no9x8vicOtuAMibScuaAxWyIY8Mm4O6yXGw1bY6wtGztiaVjNERQ9H9NricqSPzXHMmjjSVxAusReG2rA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

十年前Andrej Karpathy提出「软件2.0」时，核心是人类不再手写代码，改由梯度下降在权重空间里搜索程序；**而MIT这项研究推开的，正是大模型直接读写权重的「软件3.0」大门**。

过去我们谈论AI自我进化，想到的总是AI写代码去跑训练脚本。

**当大模型学会看穿、调试并亲手改写神经网络权重的那一刻，通往ASI的自我进化链路，才算真正接上了最后一根神经！**

参考资料：

<https://rikiyat.github.io/blog/weight-space-programming/>

<https://x.com/rikiyatakehi/status/2117313742891327994>

编辑：摩西 桃子

**秒追ASI**

**⭐****点赞、转发、在看一键三连****⭐**

**点亮星标，锁定新智元极速推送！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f15ce8a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUicQ7HgWiaUb1y6B5OM79TFzpkceWtUkI6LEwv0uYicSoM5Q3I3kDNJhxWdL3tQvbOpU3Ty7icBqnDDNd4CCu4ibiaHw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03e043a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUiag41JLcZic8QmZtJCLqgXAdlyvCN41ViaEc8T3C9HRkFBib7FhelNT3C0CrxeuyXKGDc4v31rV1smYK8mRTicyyGUSC8RfK0hLOs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8276e0a5&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI3MTA0MTk1MA%3D%3D%26mid%3D2652739976%26idx%3D2%26sn%3D82c29e8da23f98cdd6270ddbb2714244)
