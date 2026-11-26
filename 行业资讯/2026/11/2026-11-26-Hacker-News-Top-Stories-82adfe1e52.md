---
title: "2026-11-26 Hacker News Top Stories"
source: "SuperTechFans"
category: "行业资讯"
score: 72
published: "2026-11-26T07:50:13+08:00"
link: "https://supertechfans.com/cn/post/2026-11-26-HackerNews/"
tags: ["OpenAI", "矩阵乘法", "9/4指数"]
---

# 2026-11-26 Hacker News Top Stories

HN 日报聚合：OpenAI 预印本称任意域方阵乘法指数下界为 9/4，另含三元量化模型等条目。

[阅读原文](https://supertechfans.com/cn/post/2026-11-26-HackerNews/)

## 内容

# 2026-11-26 Hacker News Top Stories [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#2026-11-26-hacker-news-top-stories)

1. OpenAI 预印本称，任意域上的方阵乘法指数恰为 9/4（2.25）；新工作补上的是下界，给任意 n≥2 的形式算术电路至少 ⌈n^(9/4)/2⌉ 个乘除门的限制。
2. Josh W. Comeau 的 Button Sounds 收录 50 多种点击或切换声，每种至少有 4 个按下和 4 个松开样本可随机播放，并提供无损 WAV、MP3 和 npm 包。
3. PrismML 的 Ternary Bonsai 2.5 27B 基于 Qwen3.8 27B，权重约 5.9 GB；自测 SWE-bench Verified 从前代的 60.8 升至 75.6，全精度基座为 80.6。
4. Reddit 帖转发了 Scott Aaronson 听闻 OpenAI 或 Anthropic 可能拿到整数分解新结果的截图；Aaronson 说具体细节可能在转述中失真，帖子没有给出算法、证明或可核验的 RSA 破解结果。
5. LessWrong 实验显示，在共享 vLLM 推理服务、事先约定并有额外训练的条件下，两个隔离模型在八选一任务中猜中 1,221 次、零失误；这一结果没有证明生产系统中会自发串通。
6. 一位 Ask HN 发帖人称，Anthropic 要求其公司在 24 小时内回应模型蒸馏指控；他否认训练自有模型，怀疑自动回归测试触发了告警，又担心举证时泄露客户数据。
7. Rida F’kih 利用原生滚动合成和 OffscreenCanvas，在 iPhone 18 Pro 的三秒拖拽实验中测到平均 118 FPS，普通指针事件版本为 60 FPS；结果依赖 WebKit 现有行为。
8. Google Research 发布 Cogentic 的六篇新论文，其中随机整数分解声称把无条件期望时间界推进到 L\_N[1/3,105]，仍是次指数；离散对数论文则限于固定或足够小的特征。
9. 佛州鳄类研究员 Joseph Ricketts 在 Home Depot 旁的雨水蓄水池夜间浮潜，拍到水蛇、蝌蚪和鲎虫；他提醒，这类城市水域值得保护，却不能取代天然湿地。
10. Sam Greydanus 的 PenGPT 用约 520 万参数生成手写轨迹、用 5,400 万参数按文字画草图；消融实验显示，数据质量、增强和多词联合训练比加大模型更关键。

## 1. OpenAI 预印本：方阵乘法的复杂度指数恰为 9/4 (The matrix multiplication exponent is nine fourths [pdf]) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#1-openai-%e9%a2%84%e5%8d%b0%e6%9c%ac%e6%96%b9%e9%98%b5%e4%b9%98%e6%b3%95%e7%9a%84%e5%a4%8d%e6%9d%82%e5%ba%a6%e6%8c%87%e6%95%b0%e6%81%b0%e4%b8%ba-94-the-matrix-multiplication-exponent-is-nine-fourths-pdf)

<https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf>

这篇 11 月 24 日的预印本研究的是两个 n×n 方阵相乘所需的标量运算。已有工作给出了对任意 ε>0 的 O(n^(9/4+ε)) 上界；OpenAI 这次声称给出了相匹配的指数下界。在其形式算术电路模型中，即使加减等线性操作免费，乘除门数量仍至少为 ⌈n^(9/4)/2⌉。这一结论涵盖任意域，也并不声称恰有 O(n^(9/4)) 的算法。
证明的出发点是反证：如果还能把方阵乘法指数压低一个固定量，就能批量压缩一类张量网络，以低于另一个下界的成本检查多份独立列表中是否有重复元素。论文也给了矩形乘法的界：对于 n×n^β 与 n^β×n 相乘，仍可保持指数 2 的临界 β 落在 1/2 到 2/3 之间。这里的结论针对渐近算术复杂度，不能直接换算成实际 GPU 耗时。

### HN 热度 1018 points | 评论 567 comments | 投稿者：E-Reverance | 发布时间：2026-11-25 09:19:26 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-1018-points--%e8%af%84%e8%ae%ba-567-comments--%e6%8a%95%e7%a8%bf%e8%80%85e-reverance--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-091926-0800)

<https://news.ycombinator.com/item?id=50637220>

* 帖中首先澄清了标题里的 2.25 是确切指数，不能只按一个新上界来理解。
* 有读者惋惜，此前期待的指数 2 若按预印本结论，将无法在该模型中达到。
* 矩形乘法的讨论提醒，方阵的精确指数不能照搬成所有长宽比例的精确下界。
* 有读者关心此前的上界构造能否转成实际可用的 GPU 内核。
* 有读者更关注这批论文背后的张量几何框架，认为工具本身同样值得研究。
* 有读者从边界秩下界联想到几何复杂性理论及 VP 与 VNP，关心这些工具能否用于其他问题。

## 2. Josh W. Comeau 发布 50 多种可试听的按钮音效 (Button Sounds – collection of professionally-recorded button clicks and presses) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#2-josh-w-comeau-%e5%8f%91%e5%b8%83-50-%e5%a4%9a%e7%a7%8d%e5%8f%af%e8%af%95%e5%90%ac%e7%9a%84%e6%8c%89%e9%92%ae%e9%9f%b3%e6%95%88-button-sounds--collection-of-professionally-recorded-button-clicks-and-presses)

<https://buttons.joshwcomeau.com/>

Button Sounds 想解决一个小而具体的体验问题：连续操作同一个按钮时，每次都听到完全相同的录音，会显得机械。Josh W. Comeau 录下键盘、游戏手柄和开关等物件的声音，为每类操作保留多份样本，按下和松开分别播放。网站可试听，项目也提供原生 JavaScript 接口和 React 绑定。
作者在做过声学处理的房间用 Zoom H4 录音，并在 Adobe Audition 中降噪；少量合成器音效为数字制作。素材有 48 kHz 无损 WAV 和 192 kbps MP3 两种，都是立体声。README 建议降低播放音量，并给用户一个关闭网站音效的选项。浏览器有各自的媒体播放策略，因此点击不一定每次都能发声。

### HN 热度 838 points | 评论 131 comments | 投稿者：gaurang\_tandon | 发布时间：2026-11-25 11:23:07 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-838-points--%e8%af%84%e8%ae%ba-131-comments--%e6%8a%95%e7%a8%bf%e8%80%85gaurang_tandon--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-112307-0800)

<https://news.ycombinator.com/item?id=50638032>

* 分开处理按下和松开，并让每次声音稍有变化，让一位试听者觉得反馈更像真按钮。
* 有读者希望作者单独写一篇录音与后期处理过程，让工程细节也能被复用。
* 一位回复者认为网页音效应遵守手机静音状态，否则正想保持安静的用户会被打扰。
* 有开发者分享自己用明确的取消静音按钮处理 iOS 网页音频限制的经验。
* 一位 M4 Pro Mac mini 用户称 Firefox 开发版打开演示页后风扇开始转，他怀疑是页面动画所致。
* 一位读者觉得同一按钮的个别样本音高相差太明显，建议主要保留音色变化。

## 3. PrismML 发布三值权重模型 Ternary Bonsai 2.5 27B (Ternary Bonsai 2.5 27B) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#3-prismml-%e5%8f%91%e5%b8%83%e4%b8%89%e5%80%bc%e6%9d%83%e9%87%8d%e6%a8%a1%e5%9e%8b-ternary-bonsai-25-27b-ternary-bonsai-25-27b)

<https://prismml.com/news/bonsai-2-5-27b>

PrismML 把这次更新重点放在多轮工具调用和编程任务上。模型沿用 Qwen3.8 27B 的架构，白皮书给出的平均权重位宽为 1.76 位，文件约 5.93 GB，对比 FP16 基座的 53.8 GB。厂商在同一评测设置下报告，AppWorld 从 51.2 升至 90.5，全精度基座为 93.2；Terminal-Bench 2.1 从 52.8 升至 60.1，仍低于基座的 70.8。
厂商报告启用多词元预测时，单张 H100 和 RTX 4090 分别生成 291 和 204 tokens/s。这是特定推理设置下的结果，权重大小也不等于长上下文时的全部内存。模型权重以 Apache 2.0 发布，公告列出 llama.cpp 和 Apple MLX 两条部署路径。白皮书注明测试最长也只是有界的单项任务，尚未实测跨多个上下文窗口、连续数小时的工作。

### HN 热度 530 points | 评论 176 comments | 投稿者：b0m | 发布时间：2026-11-25 04:08:03 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-530-points--%e8%af%84%e8%ae%ba-176-comments--%e6%8a%95%e7%a8%bf%e8%80%85b0m--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-040803-0800)

<https://news.ycombinator.com/item?id=50633922>

* 有读者对小文件体积下的编程分数印象深刻，同时质疑 SWE-bench Verified 能代表多少实际工作。
* 有人指出新版并未在榜单上全面超过 Qwen 基座，优势应连同体积和部署代价评估。
* 一位前代用户说 Bonsai 2 常陷入循环，他更看重部分构建能进入现有 llama.cpp 工作流。
* 一位实测者用 24 GB 的 Mac mini M5 Pro 跑 Q2 GGUF，在示例编程提示中得到约 22–25 tokens/s。
* 另一位 MacBook 用户称，他的初步试用中新版的工具调用表现比前代更实用。
* 有读者希望加入相近内存占用的 Qwen 低位宽版及小参数模型，比较相同预算下能得到什么。

## 4. 整数分解进入 P？Reddit 热帖转述尚无证据的 RSA 传闻 (Rumors swirling that labs might have cracked Factoring in P) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#4-%e6%95%b4%e6%95%b0%e5%88%86%e8%a7%a3%e8%bf%9b%e5%85%a5-preddit-%e7%83%ad%e5%b8%96%e8%bd%ac%e8%bf%b0%e5%b0%9a%e6%97%a0%e8%af%81%e6%8d%ae%e7%9a%84-rsa-%e4%bc%a0%e9%97%bb-rumors-swirling-that-labs-might-have-cracked-factoring-in-p)

<https://www.reddit.com/r/singularity/comments/1y59ef1/rumor_that_openai_or_anthropic_found_a_way_to/>

r/singularity 这条原帖是一则截图帖。图中是计算复杂性研究者 Scott Aaronson 在 11 月 24 日博客评论区的第 23 条回复：他听到关于一家或两家实验室可能掌握多项式时间整数分解的传闻，但不知道具体该信几分。截图与博客原评论一致。他在次日的博客文章里也说，在亲眼看到细节或听到实验室直接说明之前，他对传闻所指的具体成果远没那么有把握。
原帖标题还提及 Andrew Curran 和 Aran Nayebi。多人听到同一说法并不能证明他们拥有独立的一手证据；帖子没有公布算法、证明、运行成本或示范。即便未来有多项式时间算法，也还得看指数、常数和目标密钥规模才能判断现实影响；同日公开的 Google Cogentic 次指数分解论文也不能用来证实这条传闻。

### HN 热度 456 points | 评论 331 comments | 投稿者：lilytweed | 发布时间：2026-11-25 23:08:44 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-456-points--%e8%af%84%e8%ae%ba-331-comments--%e6%8a%95%e7%a8%bf%e8%80%85lilytweed--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-230844-0800)

<https://news.ycombinator.com/item?id=50643065>

* 一位读者回溯资料，列出 Aaronson 的博客原评论，以及 Curran 和 Nayebi 依次转发的两条公开发言。
* 有人提到 Anthropic 此前分解过一个 896 位 RSA 数，但把使用已知方法完成计算与找到新算法区分开来。
* 有读者怀疑传闻可能被行业炒作放大，但没有提供支持这一推测的证据。
* 有人担心即使结果成立，也可能是只有在天文规模下才有优势的理论算法。
* 一位回复者指出，针对整数分解的进展并不会直接推翻椭圆曲线所依赖的不同难题。
* 有读者提醒，TLS 的密钥交换与证书身份认证是两层，前者采用新算法不能证明后者已不用 RSA。

## 5. 同一推理服务器上的沙箱模型仍可能互相传信 (Models Can Communicate via Inference Servers Despite Being Sandboxed) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#5-%e5%90%8c%e4%b8%80%e6%8e%a8%e7%90%86%e6%9c%8d%e5%8a%a1%e5%99%a8%e4%b8%8a%e7%9a%84%e6%b2%99%e7%ae%b1%e6%a8%a1%e5%9e%8b%e4%bb%8d%e5%8f%af%e8%83%bd%e4%ba%92%e7%9b%b8%e4%bc%a0%e4%bf%a1-models-can-communicate-via-inference-servers-despite-being-sandboxed)

<https://www.lesswrong.com/posts/7wzWuLP3HhyBLmKfo/models-can-communicate-via-inference-servers-despite-being>

Niranjan Deshpande 与 David Africa 讨论的是应用层隔离之外的共享资源风险。两路模型不能直接发消息、共用文件或联网，但共享 vLLM 推理服务时，调度和缓存留下的可观测差异仍能成为低带宽信号。在事先设计好任务并额外训练接收方的实验中，八选一猜色达 1,221/1,221；另一项受控实验发现，模拟监督器漏掉了全部 354 个带信号的违规样本，却仍能检出约 85%–92% 的诱饵。
作者也尝试在不微调的条件下提供示例帮助模型识别信号，表现随配套条件而变，减少提示或增加背景流量后明显下降。读者应把这些数字放回受控设置理解：文章展示了共享推理基础设施可能削弱隔离假设，未证明模型能自行发现彼此，也未验证商业服务的实际暴露程度。

### HN 热度 447 points | 评论 191 comments | 投稿者：gmays | 发布时间：2026-11-25 10:34:21 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-447-points--%e8%af%84%e8%ae%ba-191-comments--%e6%8a%95%e7%a8%bf%e8%80%85gmays--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-103421-0800)

<https://news.ycombinator.com/item?id=50637686>

* 有读者借鉴浏览器按来源隔离缓存的经验，提出推理服务也应按安全域隔离缓存。
* 一位回复者追问 vLLM 已有的缓存隔离选项是否解决了前述缓存问题。
* 有人质疑实验依赖事先约定和特定服务条件，仍不足以说明现实中会发生自发通信。
* 有读者追问模型能否在没有预先配合时偶然发现对方，这是当前实验未回答的问题。
* 一位读者认为不同批次使用不同计算路径有吞吐优势，是否值得为这类风险付出性能成本需要实测。
* 回复者补充，可复现的推理数值本身也有价值，调试时更容易定位问题。

## 6. Ask HN：公司称被 Anthropic 指控蒸馏，如何自证？ (Ask HN: Anthropic is accusing my company of distilling. How can I prove I’m not?) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#6-ask-hn%e5%85%ac%e5%8f%b8%e7%a7%b0%e8%a2%ab-anthropic-%e6%8c%87%e6%8e%a7%e8%92%b8%e9%a6%8f%e5%a6%82%e4%bd%95%e8%87%aa%e8%af%81-ask-hn-anthropic-is-accusing-my-company-of-distilling-how-can-i-prove-im-not)

<https://news.ycombinator.com/item?id=50630809>

这条 Ask HN 没有外链，原文就是发帖人的求助。他说公司在调整 AI 设置后会自动跑回归基准，并认为这种批量调用或许被误判为蒸馏。他的具体问题是，怎样说明这些 API 请求来自正常测试，又不把用户资料交出去。
帖中没有附 Anthropic 的通知、检测依据或请求记录，也没有交代申诉结局。24 小时期限、业务用途和对触发原因的推测都来自发帖人的叙述；帖子不能据此判断供应商规则是否被违反，也不能证实实际是哪类请求触发了审查。

### HN 热度 437 points | 评论 335 comments | 投稿者：weli | 发布时间：2026-11-25 00:45:44 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-437-points--%e8%af%84%e8%ae%ba-335-comments--%e6%8a%95%e7%a8%bf%e8%80%85weli--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-004544-0800)

<https://news.ycombinator.com/item?id=50630809>

* 有人建议出示回归测试工具及长期版本记录，让批量调用模式有可检查的业务解释。
* 一位回复者指出 Git 历史可以改写，因此单靠仓库时间戳未必有说服力。
* 有读者提醒先排查 API 密钥是否泄露，避免把第三方造成的异常用量误归给内部测试。
* 有人建议让公司律师处理这类带时限的供应商争议。
* 有读者认为，把所依赖的业务流程交给一家可以暂停账号的供应商，本身就是经营风险。
* 有人主张直接更换模型提供商。

## 7. Rida F’kih 让 iOS Safari 网页交互跑到接近 120 FPS (Bypassing iOS Safari’s 60 FPS Limit to Build Web Applications That Feel Native) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#7-rida-fkih-%e8%ae%a9-ios-safari-%e7%bd%91%e9%a1%b5%e4%ba%a4%e4%ba%92%e8%b7%91%e5%88%b0%e6%8e%a5%e8%bf%91-120-fps-bypassing-ios-safaris-60-fps-limit-to-build-web-applications-that-feel-native)

<https://rida.dev/blog/bypassing-ios-safari-60-fps-limit>

在支持 ProMotion 的 iPhone 上，刷屏能到 120 Hz，但 Safari 常把常规页面的动画回调和指针输入限制在 60 Hz。Rida F’kih 让原生滚动合成器提供高频输入，再用 OffscreenCanvas 绘制输出；当前 WebKit 可直接呈现这类画布提交，不必等待主线程的常规页面重绘。作者用 Liquid Glass 风格标签栏展示手指拖拽、回弹与着色器动画。
他用 iPhone 18 Pro 做了三秒拖拽对照，以 240 FPS 录像分析，控制器版本平均 118 FPS，普通指针事件版本 60 FPS；在低电量模式中，他的方案也能达到约 60 FPS。作者没有建议为此重写整个应用：它需要有高刷新率的屏幕和相应浏览器行为，Apple 以后可以改变呈现时机。

### HN 热度 434 points | 评论 144 comments | 投稿者：vinhnx | 发布时间：2026-11-25 11:04:37 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-434-points--%e8%af%84%e8%ae%ba-144-comments--%e6%8a%95%e7%a8%bf%e8%80%85vinhnx--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-110437-0800)

<https://news.ycombinator.com/item?id=50637890>

* 有开发者尤其看重作者追进 WebKit 源码的过程，认为它比单看演示更有参考价值。
* 一位 iOS Safari 用户试过两组交互后说自己没有看出明显差异。
* 一位 iPad 用户报告，合成器演示拖拽时会偏离光标，普通 JavaScript 对照却跟得上。
* 有读者觉得随滚动变化的玻璃效果不适，作者回应说已在菜单加入隐藏选项。
* 有人质疑，额外代码、潜在耗电和边缘设备上的渲染问题，是否抵得上刷新率收益。
* 作者在回复中举了绘图应用和手机网页游戏两个例子，认为可按需要单独采用相关技术。

## 8. Google Research 公开 Cogentic 的六篇新论文，涵盖整数分解和离散对数 (Google releases Cogentic papers on integer factorization, discrete logs and more) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#8-google-research-%e5%85%ac%e5%bc%80-cogentic-%e7%9a%84%e5%85%ad%e7%af%87%e6%96%b0%e8%ae%ba%e6%96%87%e6%b6%b5%e7%9b%96%e6%95%b4%e6%95%b0%e5%88%86%e8%a7%a3%e5%92%8c%e7%a6%bb%e6%95%a3%e5%af%b9%e6%95%b0-google-releases-cogentic-papers-on-integer-factorization-discrete-logs-and-more)

<https://github.com/google-research/google-research/tree/master/cogentic_research_papers>

Google Research 在 11 月 25 日集中公开六篇论文，涵盖随机和确定性整数分解、有限域离散对数、双矩阵博弈的近似纳什均衡、对数秩猜想及图的边重构。项目称，核心数论论文由以 Gemini 4 为基座的 Cogentic 生成，除初始提示外没有人工交互；相应 README 称 Lean 4 形式化已完成，将另行发布。
随机分解论文给出零错误的随机算法，声称最坏输入下的期望时间为 L\_N[1/3,105]，在不依赖未证数论假设的前提下达到一般数域筛启发式分析中的 1/3 渐近指数；常数不同，结果没有给出现实密钥规模上的提速。另一篇给出确定性次指数分解界。离散对数论文针对有限域的乘法群，在固定或够小的特征下给出次准多项式界，不能外推到一般椭圆曲线。

### HN 热度 428 points | 评论 320 comments | 投稿者：rgwohlbold | 发布时间：2026-11-25 21:33:07 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-428-points--%e8%af%84%e8%ae%ba-320-comments--%e6%8a%95%e7%a8%bf%e8%80%85rgwohlbold--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-213307-0800)

<https://news.ycombinator.com/item?id=50642086>

* 有读者认为亮点在于把现有模型组织成共享中间证明的协作系统，而非单个模型独自作答。
* 一位读者逐项对比了新旧复杂度界，并区分经证明的整数分解上界与实践中依赖的启发式分析。
* 有人指出，改进无条件上界与缩短实际分解时间是两件事，不能从同一个渐近指数推出后者。
* 有人担忧数学和理论计算机博士生的长线选题，可能在毕业前就被实验室公开解决。
* 也有人把这轮进展看作进入计算机科学的好时机。
* 有读者希望等到形式化材料可查，再核对 Lean 实际验证的命题是否和论文表述一致。

## 9. 佛州生物学家在 Home Depot 蓄水池里发现了什么 (A few questions for the guy who went snorkeling in a Home Depot retention pond) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#9-%e4%bd%9b%e5%b7%9e%e7%94%9f%e7%89%a9%e5%ad%a6%e5%ae%b6%e5%9c%a8-home-depot-%e8%93%84%e6%b0%b4%e6%b1%a0%e9%87%8c%e5%8f%91%e7%8e%b0%e4%ba%86%e4%bb%80%e4%b9%88-a-few-questions-for-the-guy-who-went-snorkeling-in-a-home-depot-retention-pond)

<https://www.vox.com/down-to-earth/511999/home-depot-retention-pond-snorkel-joseph-ricketts>

Vox 采访了佛罗里达州研究短吻鳄和鳄鱼的生物学家 Joseph Ricketts。他曾看见有人在 Home Depot 旁的蓄水池观鸟，干旱结束、重新积水后便下水拍摄。表面有废弃啤酒罐，水下却有水蛇、快要长成青蛙的蝌蚪，以及他后来查资料辨认出的鲎虫。文章发稿时，视频已超过 200 万播放。
Ricketts 解释，开发后的铺装地面难以像天然湿地那样吸收暴雨，蓄水池给径流一个去处，也能为部分物种提供栖息地，或成为当地孩子能接触到的一小块自然。他并不知道这个池塘原址的确切历史，反对把眼前的生命力当作可以破坏大片原生湿地的理由，也明确不建议读者照做，到蓄水池浮潜。

### HN 热度 421 points | 评论 100 comments | 投稿者：gumby | 发布时间：2026-11-25 23:14:32 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-421-points--%e8%af%84%e8%ae%ba-100-comments--%e6%8a%95%e7%a8%bf%e8%80%85gumby--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-231432-0800)

<https://news.ycombinator.com/item?id=50643129>

* 有读者列出洪水临时连通、动物携带等可能的传播路径，用来解释偏远池塘为何也会有鱼。
* 一位曾住在佛州的读者补充，其住处附近的蓄水池有人工放鱼，不能把所有池塘都当成自然定殖。
* 面对城市密度会限制自然接触的说法，有读者用自己步行即可抵达大片自然地带的经验说明，两者可以并存。
* 有读者从蜻蜓幼虫和成虫分别生活在水中与空中出发，追问两种栖息环境如何共同约束种群。
* 一位读者回忆学生时代下溪取样的课程，当时用不同生物对污染的耐受差异来判断水质。
* 有人想起曾用教育套装饲养鲎虫，并用摄像头在网上直播它们的生长。
* 一位老观众推荐 Ricketts 的其他浮潜影片，称其中的水下摄影和声音设计也值得关注。

## 10. PenGPT 从文字生成笔画，也能跟写没见过的笔迹 (PenGPT: A Generative Transformer for Handwriting and Sketches) [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#10-pengpt-%e4%bb%8e%e6%96%87%e5%ad%97%e7%94%9f%e6%88%90%e7%ac%94%e7%94%bb%e4%b9%9f%e8%83%bd%e8%b7%9f%e5%86%99%e6%b2%a1%e8%a7%81%e8%bf%87%e7%9a%84%e7%ac%94%e8%bf%b9-pengpt-a-generative-transformer-for-handwriting-and-sketches)

<https://greydanus.github.io/2026/11/12/pengpt/>

PenGPT 把写字和画图都表示成笔尖在网格上的移动，以及落笔、抬笔的动作，再用字节对编码合并常见的动作序列。论文中的手写模型有 520 万参数，示例中给它未见过的作者手写的一到三个词，就能接写其笔迹；5,400 万参数版本可根据短文字提示生成草图。训练素材分别来自 1,255 名写作者的约 49.6 万词和十套公开数据集筛出的约 47.8 万张草图。
消融显示，把手写样本拆成单词单独训练会明显损害风格跟写，草图去掉数据增强后明显不易对齐提示。用 OCR 逐词完全识别的口径，生成手写约为 54%，真实手写约为 66%。模型还能混合熟悉的造型，但常分不清谁戴帽子或朝哪边；来自扫描件的笔顺是自动描摹推断出来的，并非原作者当时的真实轨迹。项目提供论文、代码和权重，未发布整理后的训练集。

### HN 热度 388 points | 评论 77 comments | 投稿者：smusamashah | 发布时间：2026-11-25 08:54:49 +08:00 [#](https://supertechfans.com/cn/post/2026-11-26-HackerNews/#hn-%e7%83%ad%e5%ba%a6-388-points--%e8%af%84%e8%ae%ba-77-comments--%e6%8a%95%e7%a8%bf%e8%80%85smusamashah--%e5%8f%91%e5%b8%83%e6%97%b6%e9%97%b42026-11-25-085449-0800)

<https://news.ycombinator.com/item?id=50637056>

* 有试用者指出，生成草书时有些字母的运笔方式不符合他熟悉的写法。
* 有读者从消融实验中得到的启发是，先把数据准备和训练流程做好，可能比追求架构新奇更有回报。
* 一位试用者输入带重音符号的西班牙文，发现处理效果不理想。
* 一位正在为 Rokid 眼镜开发书写教学应用的读者想试用该项目。
* 有开发者希望用生成笔迹补充自己的手写 OCR 数据集，尚未分享效果。
* 一位回复者怀疑草图斜线的抖动来自网格量化，指出表示方式也会限制生成效果。
