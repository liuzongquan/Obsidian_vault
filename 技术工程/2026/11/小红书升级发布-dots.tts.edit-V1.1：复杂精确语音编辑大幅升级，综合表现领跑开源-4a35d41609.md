---
title: "小红书升级发布 dots.tts.edit V1.1：复杂精确语音编辑大幅升级，综合表现领跑开源"
source: "小红书技术REDtech"
category: "技术工程"
score: 84
published: "2026-11-11T17:59:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497143&idx=1&sn=2123049e80566a1cecdf5328ee0c9cb7"
tags: ["dots.tts.edit V1.1", "语音编辑", "小红书"]
---

# 小红书升级发布 dots.tts.edit V1.1：复杂精确语音编辑大幅升级，综合表现领跑开源

小红书升级发布端到端语音编辑模型dots.tts.edit V1.1，新增局部风格编辑，称开源综合表现领先。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg4OTc2MzczNg==&mid=2247497143&idx=1&sn=2123049e80566a1cecdf5328ee0c9cb7)

## 内容

REDtech 2026-11-11 17:59 上海

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=adab7ccf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FP9Hs04VFGRlR0zoZ6Kc0LSXnbZiaaXQc0Mdbr40qDnc3dS6HRj47KQY2TORQwsrkInMFZca6l2d0T2Gjb5QC2CQLUU0sHhcOONp00koFVJTg%2F0%3Fwx_fmt%3Djpeg)

小红书端到端语音编辑模型 dots.tts.edit V1.1 升级发布，新增局部风格描述编辑，韵律与情感编辑效果大幅提升，综合表现开源领先。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06a0e8cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FP9Hs04VFGRmiclJs5Yo9C0346xZXhlibmyB7rbGh4LFE5k1cfXxrk2rHfNY1K5aDpu7Qkfs0OPncgZY1rFq94XSG75SMdrSCNLnZ0rYaDTVMU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=66b48c84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRnwZh3ZwIyuQslesJqqWq0aN6XYZlw3Nw7pfn9PwPFG746QKRAC0UzyaTtZx4xSTgicpM6g7khKOYpNh1ghibz6UIYtmM0QZR3w0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

配音录好了，名字需要替换；词句都对，某处的语气、语速或停顿却还差一点。能否只改这些地方，让其余内容和声音特征保持稳定，整段语音仍然自然流畅？

近日，小红书升级发布端到端精确语音编辑模型 dots.tts.edit V1.1，面向的正是这类需求。用户选中转录中的词句，设置文字修改或声音参数，即可对已有语音进行局部编辑，多处修改也可一次完成。

此次 V1.1 升级新增局部风格描述编辑能力，并大幅提升韵律与情感编辑效果。在 doteBench 精确语音编辑评测中，V1.1 的综合表现领先 AuK、Ming-UniAudio、Step-Audio-EditX 等开源模型；在第三方评测 SpeechEditBench 上，文本、情感和韵律编辑也取得了开源最佳成绩。

除了模型与推理代码，训练数据构造管线（<https://github.com/studio-dots-ai/dots.tts.edit-data-pipeline）和> 精确语音编辑评测基准doteBench（<https://github.com/studio-dots-ai/doteBench）精确语音编辑评测基准也配套开源。>

**01**

**先听：两位说话人，一次完成多处修改**

dots.tts.edit 支持中英文双语和多说话人语音的编辑。下面的例子是一整条语音，混合了两种语言、两位说话人。文本替换、局部情绪、语速和停顿同时交给模型，通过一次生成完成：

**原始文本：**我要说今晚我真的很高兴和自豪能来到这里。 To be or not to be, that is the question; whether 'tis nobler in the mind to suffer the slings and arrows-What? No, Hamlet speaking.

**编辑指令：**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=56d24dd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRmLCWdFwBhLrlHMEXJVwX8ibdwGsKAicYAXO0ojrXEcLvEmXAUANrnolTnp30aFziaMRfQfbv4SsC3CuhrB5DEQ0DGaubOJnvMTUw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

以下为 dots.tts.edit 模型生成结果

**目标文本：我要说今晚我真的很高兴和自豪能来到上海交通大学 X-LANCE 实验室。 To be or not to be, that is the question; whether 'tis nobler in the mind to suffer the slings and arrows-What? No, Hamlet speaking.**

在这组案例中，dots.tts.edit 成功执行了所有编辑操作，保留了两位说话人的声音特征。未编辑部分得到充分保持，修改后的片段与前后语音衔接自然。

**02**

**一段录音，多种改法**

同一句话，既可以调整局部表达，也可以改变其中的内容。

**中文**

周末我们去海边散步，晚上再一起吃饭。

以下为 dots.tts.edit 模型生成结果

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=db54f5dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRkkeIRM6zq32yhjofcbRDDQ8iab0q5ZibIljJ5pOgrNJLH5mARw2l7eHX2QBFm5ZYg5DRr11QyHsz44q0xrNnEzAR442SkmO0gSI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0ba5294c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRn5agg326W1LMwtBwMeK7n9Wp2Yu59w6Bf7p0HcI7GyTuN5xzfahCFaNtT0u5UjCzPAWMB5xgKXkuZCDHh08kH2aCMSUCqnuAA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0864d93d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRmFFLy2vialPd7qRouhichV3tCVwIEeIHN9ibdE2l8D8BeBeNnRjcdQ93wt1ibDQzZkjvY6W7OzW5ruOvYMGPkzhvRTDK4yDDPVNZ4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**英文**

To be or not to be, that is the question; whether 'tis nobler in the mind to suffer the slings and arrows-What? No, Hamlet speaking.

以下为 dots.tts.edit 模型生成结果

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc86508c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRlrX2fDFP73daECB0oEtC9ykIVE9oKu2FibIjnkskR2xwr2wy17QE8YNicIibbINUS5yF9mrCu4Qpr2hqkAlNcAGdcIV6QTvjfqjE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd79e5e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRmcwUlrWsicquVeAlhe4u15vx4zpUiaNl5wRyJMGrOueIlibRQmJPBSibmiaR7bGl6iajVwzu05sttjtygIRGkibIylIbdfiaeF6oQ41cs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a93e302c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRlmOwyLyXGTGK9PIoobZPiceyw1jHUmljxASatiaibAp8m7n2lrn7lpT2HYT7bgcxDOZ3knaqwAicaXttoDrlY4uGunvW5TkwVs2Ps%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

更多局部修改、双语、多人及背景声案例，可在 演示页面 （<https://dots-studio-dots-tts-edit-demo.static.hf.space/> ） 试听。

**03**

**模型与数据**

**模型基座与架构**

局部改词或调整语速，都会改变片段长度；修改后的声音还需要与整段语音自然衔接。这要求模型既理解局部编辑目标，也能利用完整录音中的上下文。

dots.tts.edit 基于 dots.tts 的连续自回归架构，在 AudioVAE 的连续隐空间中生成语音。模型读取源录音、转录和编辑要求，生成完整的编辑结果。得益于自回归架构，模型无需输入语音与文本的时间对齐，也无需单独预测时长，而是通过结束信号（EOS）自行决定何时结束生成。所有编辑类型共享同一个模型。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=74162286&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRkwEUVrczVCwVoRRzgP7qWxGnWDjzPDX55aRKiachfD63jLRf97m4F7oiaGUkOdfZ5kxfxWsJqO3Jav2ibYQ85NAmFphL5G2KlChA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**半形式化编辑指令**

精确编辑首先要说清“改哪里”和“怎么改”。项目采用与转录对应的半形式化编辑指令，将操作直接绑定到具体词句或边界，明确、准确地定位编辑目标。参数既可以是语速倍率、音高变化，也可以是自由形式的自然语言描述。这套指令以明确、可检查的目标定位保证操作描述的可靠性，同时保留灵活的描述接口和扩展空间。

为方便实际使用，项目还提供可本地部署的 语音编辑应用（<https://dots-studio-dots-tts-edit.hf.space/）。界面将指令呈现为高亮选区与操作标签，使用者可以直接选中片段、设置参数、组合操作并试听结果；应用代码随模型一起开放。>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=039fb0c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRmkibWcjeXISMkUvUkDwiaHKrlLAH2bvmxSoZIIm1k9EZZWz13eB57JOSf1fv3SFeEeoTSQKia0lA4CREeQ5ZCtcia6m0BARCWcwPU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**数据管线**

要让模型学会局部编辑，训练样本需要只改变指定内容，同时保留其余声音特征。然而，自然录音中很难找到这样的成对语音；分别合成前后两段，容易引入音色、节奏等无关变化，直接拼接局部片段又可能造成衔接生硬。为此，配套的 数据构造管线（<https://github.com/studio-dots-ai/dots.tts.edit-data-pipeline）> 围绕明确的编辑操作生成样本，尽量复用周围语音、修复局部衔接，再筛选编辑准确且声音自然的样本。多类编辑共同训练，并混合语音合成样本，让模型在学习编辑的同时保留语音合成能力。

**04**

**改对了，还要听着自然**

现有语音编辑评测对局部修改的考察还不够完整：改动是否准确、其余部分是否保持，需要放在一起衡量。为此，项目推出中英双语精确语音编辑评测基准 doteBench，同时评估指令执行、局部保持和音频质量。

* **指令执行：**目标文本、情绪、语速、音高与停顿是否按要求变化。
* **局部保持：**检查未指定区域的内容、时长、音高与说话人特征。
* **音频质量：**关注整体听感、清晰度和编辑区域前后的衔接。

dots.tts.edit V1.1 在 doteBench 五类编辑场景的指令执行与局部保持上取得整体领先表现，音频质量与参与比较的开源系统相当。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57972374&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRnehSJTnhrKRz6cHpYosHGxK0RRIFuD6QCUl1IibOnJEaubWhRQicujODcx6rXIMkBLU0Hyud7jVq1zaP2oeQic62kVGMBkxKaoJ0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图中的黑色实线代表 dots.tts.edit，其他折线代表对比模型。外圈蓝色、橙色和绿色分别对应指令执行、局部保持和音频质量。各项指标按固定尺度归一化，越靠外表示该项表现越好。沿着同一根轴比较，就能看到模型在“改得准”“保留得好”和“听着自然”上的表现。

实际编辑往往需要反复调整：先改台词，再调语气，最后补一个停顿。doteBench 也支持这样的**逐步编辑**评测，每一步都以上一步生成的语音为输入，检验多次修改后能否继续改准、保留好其余内容。在这一设置下，dots.tts.edit 在组合编辑上也领先已有开源模型。整条指令全部完成的成功率为 **42.92%**，达到已有开源模型中表现最好的 **18.33%**的 **2 倍以上**（见论文表 6，Sequential 部分的 All 列）。

在第三方评测 SpeechEditBench 上，dots.tts.edit V1.1 的**文本、情感和韵律编辑均取得了对比开源系统中的最佳联合成功率**，分别为 **94.00%、15.07% 和 91.50%**。其中，韵律编辑也超过了论文中参与比较的闭源系统。与各项最强开源基线 AuK 的对比见下图。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=261080ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FP9Hs04VFGRkntDnkwCJusljLNr7mmpc1lM2GIlJQGKfRGqNGwDZn4rkoibRM3rG1fNJ4bQJSm2WpKejic2Qxczn4NPAjCKGibiad50o8S4aboWE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

主观听测也表明，dots.tts.edit 在指令遵循和局部保留两个方面获得了高于已有基线模型的平均偏好评分。

听测设置与完整结果见 论文（<https://arxiv.org/abs/2608.02673）。>

**05**

**模型与配套工具，一套开放**

dots.tts.edit 的开源套件包括论文、模型权重、在线编辑应用、推理代码、数据构造管线、doteBench 评测集和演示页面。创作者可以试听案例、直接编辑录音；开发者可以部署模型、接入应用，并复用数据构造管线与评测工具。

* Demo Page：

  <https://dots-studio-dots-tts-edit-demo.static.hf.space/>
* 交互式 Playground：

  <https://dots-studio-dots-tts-edit.hf.space/>
* 模型权重：

  <https://huggingface.co/dots-studio/dots.tts.edit>
* 代码：

  <https://github.com/studio-dots-ai/dots.tts>
* 数据构造管线：

  <https://github.com/studio-dots-ai/dots.tts.edit-data-pipeline>
* doteBench 评测基准：

  <https://github.com/studio-dots-ai/doteBench>
* 论文：

  <https://arxiv.org/abs/2608.02673>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=539ca6a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FP9Hs04VFGRklvb6tkd7txicSsiabxqB3VuXriaUafPzraPG652Y8s3y97IBfYyHKHwtjgMRe8EiaDicicTPPnGp9ULDicd16t2481bPPp0N7bC0iatA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=d6a6036d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg4OTc2MzczNg%3D%3D%26mid%3D2247497143%26idx%3D1%26sn%3D2123049e80566a1cecdf5328ee0c9cb7)
