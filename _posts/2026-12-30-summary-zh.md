---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 36 条内容中筛选出 20 条重要资讯。

---

**科技新闻**
1. [GL\_n 数域上朗兰兹互反律与 Grand Riemann Hypothesis 的声称证明](#item-tech-news-1) ⭐️ 9.0/10
2. [研究披露 26 年历史的 glibc 本地提权漏洞](#item-tech-news-2) ⭐️ 9.0/10
3. [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](#item-tech-news-3) ⭐️ 8.0/10
4. [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [谷歌 Gemini 测试端侧离线对话，可下载 Gemma 4 模型](#item-tech-news-5) ⭐️ 8.0/10
6. [Telegram 开源 TinyASR：INT4 量化 Zipformer 支持 75 种语言](#item-tech-news-6) ⭐️ 8.0/10
7. [英伟达客户开始考虑替代芯片，谷歌预计 2027 年产量追平英伟达](#item-tech-news-7) ⭐️ 8.0/10
8. [字节跳动发布 SeedWorld 世界模型，称五项公开基准成绩均居首](#item-tech-news-8) ⭐️ 8.0/10
9. [40C3 演讲：隐私是手段而非目标](#item-tech-news-9) ⭐️ 7.0/10
10. [Marlin-4B：2.6GB 模型以 115T/s 推理速度超越 Mistral 24B 和 Gemma 12B](#item-tech-news-10) ⭐️ 7.0/10
11. [欧洲电力实时仪表盘：各国发电结构与跨国电力流动](#item-tech-news-11) ⭐️ 7.0/10
12. [从零构建语言模型：小型、奇特且需求旺盛](#item-tech-news-12) ⭐️ 7.0/10
13. [Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio 完成 3D 打印](#item-tech-news-13) ⭐️ 7.0/10
14. [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查](#item-tech-news-14) ⭐️ 7.0/10
15. [SpaceX 向 FCC 申请部署 605 颗 Lunarlink 月球通信卫星](#item-tech-news-15) ⭐️ 7.0/10
16. [美国监管机构将特斯拉电子门把手调查扩大至约 370 万辆](#item-tech-news-16) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 云 TPU 后端发布：图像与视频生成](#item-tech-blog-1) ⭐️ 6.0/10

**财经新闻**
1. [2026 年预测市场回顾与 2027 年展望](#item-finance-news-1) ⭐️ 8.0/10
2. [2027 年国家补贴政策公布，住宅电梯更新和清洁机器人纳入支持范围](#item-finance-news-2) ⭐️ 7.0/10
3. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GL\_n 数域上朗兰兹互反律与 Grand Riemann Hypothesis 的声称证明](https://github.com/constantterm/gln) ⭐️ 9.0/10

GitHub 仓库 constantterm/gln 声称给出了数域上 GL\_n 的朗兰兹互反律证明，并可能同时解决多个重大数学开放问题，包括数域上椭圆曲线模性、Fontaine-Mazur、广义 Ramanujan 和 weight-monodromy 猜想。Hacker News 讨论显示社区正在积极核查该证明的出处与来源，但目前尚未提供独立验证结果。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹互反律是朗兰兹纲领的核心猜想之一，旨在将自守表示与 Galois 表示联系起来。社区讨论提到该仓库可能包含 Alpoge 此前发布版本中未删减的内容，并指出此前已有删减版发布。

**「影响」** 如果该证明成立，它可能同时解决多个 Millennium 级别的开放问题，包括数域上椭圆曲线模性、Fontaine-Mazur、广义 Ramanujan 和 weight-monodromy 猜想。社区讨论还提到它可能影响研究结构，使形式化问题一旦提出后解决时间大幅缩短。

**「社区讨论」** 社区成员指出该仓库可能来自 Alpoge 或其合作者，依据是 100 列换行格式与此前删减版一致。另有成员列出若证明成立可能解决的 ProofAtlas 前 100 开放数学问题，包括朗兰兹互反律、数域上椭圆曲线模性、Fontaine-Mazur、广义 Ramanujan 和 weight-monodromy 猜想。

**标签**: `#mathematics`, `#number theory`, `#Langlands program`, `#open problems`, `#breakthrough`

---

<a id="item-tech-news-2"></a>
### [研究披露 26 年历史的 glibc 本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

研究人员披露了一个存在 26 年的 glibc 本地提权漏洞，可能允许无特权用户无需密码即获得 root 权限。该漏洞影响广泛部署的 Linux 系统，但目前没有可用的源代码内容，因此具体组件、触发条件和受影响版本尚无法确认。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 是 Linux 系统中广泛使用的 C 标准库，本地提权漏洞通常意味着攻击者需要先拥有受限的本地账户，再利用系统组件缺陷提升权限。由于缺少原始披露内容，本文无法确认该漏洞与先前 glibc 安全修复或具体历史版本之间的关系。

**「社区讨论」** 评论者 BoppreH 认为，漏洞成因涉及多处不必要的字符串操作，包括特权环境变量黑名单遗漏、字符集名称可接受可编程替换规则，以及未知选项被忽略等；这些是社区对技术成因的观点，并非已确认的漏洞细节。另一位评论者 tux1968 表示，文章似乎没有提供 exploit.py，因此无法自行验证漏洞是否可用。

**标签**: `#security`, `#Linux`, `#glibc`, `#privilege escalation`, `#vulnerability research`

---

<a id="item-tech-news-3"></a>
### [谷歌测试环境遭入侵，两款 Gemini 模型代码被窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，2026 年 12 月 24 日至 25 日，其托管 Gemini 模型的独立云测试环境遭到网络入侵。攻击者利用与员工凭据相关的漏洞，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款已广泛提供模型的代码副本。谷歌安全团队已阻断攻击者访问，并称未发现模型被篡改、内部人员参与、客户或用户数据遭未授权访问，也未触及未发布的下一代模型。谷歌正配合执法部门调查。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 谷歌于 2026 年 12 月 29 日公开披露此次入侵事件，攻击发生在 12 月 24 日至 25 日的圣诞节期间。攻击者利用涉及员工凭据的漏洞进入测试环境，窃取了 Gemini 4 Hydrogen 和 Gemini 4 Carbon 两款模型的代码副本。谷歌称这是针对 AI 公司模型代码的窃取和蒸馏尝试持续增多的背景下发生的一起事件。

**「影响」** 据 The Guardian 报道，安全专家 Isaac Evans 称这是首个公开已知的从领先 AI 公司窃取代码的案例。谷歌表示产品运营未受影响，安全团队已阻断攻击者访问，但专有模型代码的泄露对谷歌构成重大损失。

**「社区讨论」** 社区讨论聚焦于事件细节的不透明性。有评论指出谷歌博客称攻击者获取的是两款已公开模型的“代码副本”，但随后又称未发现攻击者访问“其他模型”，措辞令人困惑，可能意味着实际提取的是推理引擎而非模型权重本身。也有评论质疑谷歌在未影响用户数据的情况下主动公开此事的动机，与许多公司隐瞒安全事件的惯例形成对比。

<details><summary>参考链接</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Google Confirms Hackers Stole Gemini 4 AI Model Code in Christmas Cyberattack</li>
<li>Attacker copied code from two Gemini models out of a Google testing environment</li>
<li>Cyber-attackers steal code linked to Google’s Gemini AI models | Google | The Guardian</li>
<li>Hackers Stole Code From Gemini 4 AI Models, Google Says</li>

</ul>
</details>

**标签**: `#security`, `#AI infrastructure`, `#incident response`, `#zero trust`, `#Google`

---

<a id="item-tech-news-4"></a>
### [ConfusedTCP：Linux 默认配置下的远程内核内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP 是 Linux 内核中一个远程内存损坏漏洞，影响默认配置，攻击者可通过 IPv6 触发内核内存损坏。社区讨论指出受影响版本范围需要修正，7.4 版本不受影响。漏洞根源在于 IPv6 套接字可处理 IPv4 数据包的设计缺陷，OpenBSD 曾因类似设计问题提前移除了该功能。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「技术背景」** 该漏洞涉及 Linux 内核中 IPv6 套接字处理 IPv4 数据包的设计问题。OpenBSD 社区曾因认为这种跨协议处理是不必要的复杂性和不良模式，提前移除了 IPv6 套接字使用 IPv4 的能力。社区成员 wahern 指出，OpenBSD 的做法体现了对这类设计缺陷的预防性治理。

**「影响与缓解」** 受影响系统可通过 iptables 规则缓解攻击，社区成员 jwilk 提供了修正后的正确命令：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\`。需注意该命令在邮件列表归档中因格式问题被截断，应使用上述完整版本。

**「社区讨论」** 社区成员 grey-area 质疑该漏洞在补丁发布后才被公开的披露模式，并指出受影响版本范围标注有误，7.4 版本实际不受影响。成员 socketcluster 则从代码规模角度评论，认为超过一定代码行数的项目几乎不可能保持安全，修复一个 bug 可能引入新的问题。

**标签**: `#Linux kernel`, `#security vulnerability`, `#IPv6`, `#remote exploitation`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [谷歌 Gemini 测试端侧离线对话，可下载 Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 8.0/10

谷歌正为 Gemini 测试端侧离线对话功能，用户可下载 Gemma 4 模型在本地生成回复，并在同一对话中切换云端与端侧模型。安卓版 Google 应用 APK 拆解显示，测试界面将 Gemma 4 列为可下载模型，下载包约 2.6 GB，并含后台下载、校验和失败重试机制。谷歌尚未公布上线时间，现阶段也无法实际测试离线回复效果。

telegram · zaihuapd · 12月29日 15:26

**「背景」** 此前 Gemini 的对话能力依赖云端模型，端侧推理能力有限。此次 APK 拆解发现测试界面将 Gemma 4 列为可下载模型，并支持在同一对话中切换云端与端侧模型，标志着谷歌正探索端侧离线对话的架构方案。

<details><summary>参考链接</summary>
<ul>
<li>Google could soon let you chat with Gemini even when your phone is offline</li>
<li>Gemini Is Preparing a Gemma 4 Switch for Offline Chats [APK Teardown]</li>
<li>Gemini may soon keep chatting offline with an on-device Gemma 4 model - Arageek</li>

</ul>
</details>

**标签**: `#Google Gemini`, `#On-device AI`, `#Gemma 4`, `#Android`, `#APK teardown`

---

<a id="item-tech-news-6"></a>
### [Telegram 开源 TinyASR：INT4 量化 Zipformer 支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 在 GitHub 与 Hugging Face 上开源了 tinyasr 语音识别库，提供 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个模型约 30–38 MiB。模型可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。创始人 Pavel Durov 称其为 Hugging Face 全类别排名第一、75 种语言里最好的端侧语音转文字模型，但这些属于宣传性说法而非独立验证结果。

telegram · zaihuapd · 12月29日 16:11

**「背景」** tinyasr 是一个轻量级语音识别库和量化 INT4 Zipformer 模型集合（同时提供对应的 float32 检查点），以约 30–38 MiB 的极小下载体积为 75 种语言提供有竞争力的多语言 ASR 精度。模型采用流式 .tzf 加载和分块滑动窗口文件转录，INT4 权重在内存中保持量化状态，加载后约占用 40–46 MB 内存。

**「影响」** 对于需要在资源受限设备上部署多语言语音识别的开发者，tinyasr 提供了 Apache-2.0 许可的开源方案，可在移动端、桌面端和浏览器端直接运行，降低了端侧 ASR 的集成门槛。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>

</ul>
</details>

**标签**: `#speech recognition`, `#edge AI`, `#open source`, `#multilingual models`, `#model compression`

---

<a id="item-tech-news-7"></a>
### [英伟达客户开始考虑替代芯片，谷歌预计 2027 年产量追平英伟达](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

路透社 12 月 29 日援引知情人士报道，英伟达客户越来越愿意讨论改用谷歌和 AMD 芯片，谷歌预计 2027 年芯片产量追平英伟达。Meta 已同意向谷歌与黑石的合资公司租用 2027 年大部分 TPU（谷歌自研 AI 芯片）产能。英伟达称芯片供不应求，预计下一财年营收增长 75%，但财务影响短期可能有限。微软商业业务 CEO 表示不想受制于任何一家供应商，将继续自研芯片。黄仁勋上月辞职后复职，公司仍面临美国议员审查。

telegram · zaihuapd · 12月30日 02:09

**「背景」** 英伟达长期主导 AI 芯片市场，但谷歌 TPU、AMD 及各大云厂商自研 ASIC 等替代方案正在快速崛起。据行业分析，英伟达目前仍持有约 70%的 AI 芯片市场份额，但随着谷歌、亚马逊、Meta、微软和 OpenAI 投入数十亿美元开发专用芯片，该份额预计将逐步侵蚀。2026 年加速器市场变化迅速：谷歌 Ironwood 已定价并普遍可用，英伟达 Blackwell Ultra 正在出货，Rubin 正在爬坡，AMD 已推进至 MI350/MI400 系列，谷歌也将 TPU 8 拆分为训练优化和推理优化系统。

**「影响」** Meta 租用谷歌 TPU 产能标志着大型云厂商正在实质性分散 AI 芯片供应链依赖，而非仅停留在评估阶段。对于依赖英伟达 GPU 的 AI 基础设施采购方而言，这意味着 2027 年起可能获得更多非英伟达算力选项，但短期内英伟达芯片仍供不应求，其下一财年营收增长 75%的预期表明替代效应尚需时间显现。AMD 方面已与 OpenAI 达成协议，自 2026 年下半年起供应数十万颗 AI 芯片（包括 MI450 系列），进一步加剧竞争格局。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dataknobs.com/generativeai/8-tpu-gpu/google-tpus-vs-nvidia-amd-gpus.html">Google TPU vs NVIDIA vs AMD: 2026 AI Accelerators</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/custom-ai-asics-examined-from-broadcom-to-mtia">The custom AI ASIC state of play (May 2026) — Broadcom deals ...</a></li>
<li><a href="https://metarix.io/ai-chip-market-share">AI Chip Market Share 2026 : Nvidia , AMD , TPU · Metarix</a></li>
<li><a href="https://www.fool.com/investing/how-to-invest/stocks/nvidia-competitors/">A deep dive into Nvidia &#x27;s competitors in the AI chip market .</a></li>

</ul>
</details>

**标签**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#供应链`, `#科技行业`

---

<a id="item-tech-news-8"></a>
### [字节跳动发布 SeedWorld 世界模型，称五项公开基准成绩均居首](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 8.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，可通过提示词或图片生成支持实时交互的虚拟世界。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10。该预览版目前仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景说明」** 世界模型旨在通过生成式 AI 构建可交互的虚拟环境，用于模拟物理世界并支持机器人训练等应用。SeedWorld 支持用户分别控制视角、物体运动和事件，可用键鼠或文字指挥角色，也能拖动物体指定轨迹并同步生成声音。

**「影响与限制」** 若基准成绩可复现，SeedWorld 可能为实时交互式内容生成和机器人训练提供新的基础设施，但目前仅为预览版且主要面向受邀企业，实际效果、可复现性和公开评测细节仍需进一步验证。

**标签**: `#人工智能`, `#世界模型`, `#生成式AI`, `#机器人`, `#字节跳动`

---

<a id="item-tech-news-9"></a>
### [40C3 演讲：隐私是手段而非目标](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

在第 40C3 大会上的一场演讲提出，隐私增强技术（PETs）应当被视为实现更广泛目标的工具，而不应被当作目的本身。该观点引发了 Hacker News 社区关于监控、定向广告和默认数据保护的讨论。演讲者认为，单纯部署 PETs 并不能自动解决数据滥用问题，还需要关注技术的实际使用方式。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景」** 隐私增强技术（PETs）是一类旨在保护个人数据的技术手段，包括匿名化、差分隐私、安全多方计算等。该演讲的核心论点是：PETs 本身只是工具，其价值取决于它们服务于什么目标——例如防止监控、保护个人自主性，或限制数据滥用。将 PETs 视为目的本身，可能导致技术部署后隐私状况并未实质改善。

**「社区讨论」** Hacker News 评论者对演讲的核心论点存在分歧。class3shock 认为，在某些国家已要求实名上网、VPN 面临禁令的现实中，讨论隐私是手段还是目标过于抽象，真正的问题是普通人已无法实现隐私。smallnix 则指出演讲可能将 PETs 等同于隐私本身，从而得出需要超越隐私的结论，但更准确的说法应是 PETs 不等于隐私，隐私仍然是目标。AlienRobot 进一步主张隐私是默认状态——若非主动分享，任何获取该信息的行为都属窥探。

**标签**: `#privacy`, `#privacy-enhancing technologies`, `#surveillance`, `#software engineering`, `#technology policy`

---

<a id="item-tech-news-10"></a>
### [Marlin-4B：2.6GB 模型以 115T/s 推理速度超越 Mistral 24B 和 Gemma 12B](https://github.com/simeronAI/marlin) ⭐️ 7.0/10

SimeronAI 发布的 Marlin-4B 是一个仅 2.6GB 的 4B 参数开源模型，据称在本地推理速度上达到 115T/s，并在部分基准测试中超越了 Mistral 24B 和 Gemma 12B。该模型可在消费级硬件上本地部署，社区用户已在 M2 Air 上实测运行。然而，社区对基准对比的公平性提出质疑，指出 Mistral 24B 已被官方弃用，且 Marlin-4B 在面对新造术语时存在严重幻觉问题。

hackernews · CostasSarantino · 12月29日 15:45 · [社区讨论](https://news.ycombinator.com/item?id=51105330)

**「背景」** 小型语言模型（SLM）近年来成为本地推理和高效 AI 部署的重要方向。与需要大量 GPU 资源的大型模型相比，4B 参数级别的模型可在普通笔记本上运行，适合隐私敏感或离线场景。社区讨论中提到的 Gemma 4 E4B 是 Google 推出的同级别模型，在 GPQA Diamond、MMLU-Pro、LiveCodeBench v6 和 IFEval 等基准上表现优于 Marlin-4B，表明该领域竞争激烈。

**「影响」** 对于希望在本地部署 AI 模型的开发者而言，Marlin-4B 提供了一个轻量且快速的选项，尤其适合代码查询等窄任务场景。但用户需注意其幻觉问题——当遇到训练数据中不存在的新造术语时，模型会快速产生错误输出。建议在部署前针对具体任务进行充分测试，并考虑与 Qwen 3.5 4B 等在工具调用方面表现更稳定的模型进行对比评估。

**「社区讨论」** 社区讨论主要围绕基准对比的合理性展开。用户 simjnd 指出标题中引用的 Mistral 24B 实为一年半前发布的模型且已被官方弃用，击败它并不令人印象深刻。用户 free652 提供了 Gemma 4 E4B 的对比数据，显示其在多项基准上均优于 Marlin-4B。用户 keyle 分享了 M2 Air 上的实测体验，确认速度表现良好但幻觉问题严重。用户 go\_elmo 则认为针对单一框架进行 LoRA SFT 微调小型模型是本地部署的可行策略。

**标签**: `#small language models`, `#local inference`, `#model efficiency`, `#AI benchmarks`, `#open-source AI`

---

<a id="item-tech-news-11"></a>
### [欧洲电力实时仪表盘：各国发电结构与跨国电力流动](https://380kv.eu/) ⭐️ 7.0/10

380kv.eu 是一个实时欧洲电力仪表盘，展示各国发电结构以及跨国电力流动情况。该项目以数据可视化为主，评论者认为其可视化效果较好，并提供了国家层面的发电结构对比和跨境电力价格观察。

hackernews · plurby · 12月29日 16:56 · [社区讨论](https://news.ycombinator.com/item?id=51106419)

**「背景概念」** 欧洲电力市场高度互联，不同国家的发电结构差异明显，例如法国以核电为主，挪威以水电为主，德国和意大利则更依赖风能、天然气等。实时仪表盘通常通过展示发电占比和跨境输电功率，帮助用户理解电力如何在不同国家之间流动。

**「实际用途」** 对关注能源转型、电网运行和跨境电力贸易的用户而言，该仪表盘可用于快速比较各国发电结构，并观察电力出口、进口及价格差异。不过，评论者指出其可视化未展示进口电力的具体来源国家，因此跨境来源分析仍需结合其他数据。

**「社区讨论」** 评论者 thunfischtoast 对比了法国、德国、意大利和挪威的发电结构；gniv 则根据仪表盘数据指出，法国向瑞士输送约 2.25GW、瑞士向意大利输送约 2.51GW，并认为瑞士在跨境电力贸易中获得了可观收益。Fabricio20 还询问 380kv.eu 是否与 50hertz 相关，并希望看到进口电力的来源国家。

**标签**: `#electricity infrastructure`, `#energy data`, `#real-time visualization`, `#power grids`, `#open data`

---

<a id="item-tech-news-12"></a>
### [从零构建语言模型：小型、奇特且需求旺盛](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

Aurelie Herbelot 在第 40 届混沌通信大会（40C3）上发表了一段 38 分钟的演讲，展示了如何通过对话方式训练一个拥有 1000 万参数的语言模型。她的团队为此开发了一个基于 Flask 的应用程序，并利用该工具在约 30 万个单词上训练了一个名为 Botchen 的聊天机器人，将其角色设定为关注小动物和环保主义。该项目主要作为一个艺术项目，旨在普及大语言模型能力并揭示其缺陷。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景」** 大语言模型通常需要海量数据和算力来训练，普通用户难以参与其中。Herbelot 的项目试图通过交互式对话的方式降低门槛，让非专业人士也能体验模型训练过程，同时借此观察模型在表达语言时存在的系统性遗漏。

**「影响」** 该项目为对语言模型感兴趣但缺乏大规模算力资源的开发者和爱好者提供了一个可操作的入门路径。演讲幻灯片中列出的模型未能充分表达的语言现象——包括否定、量化、泛指、可能世界、内涵、模态、溯因推理以及个人方言等——也引发了对当前模型能力边界的进一步思考。

**「社区讨论」** 评论者 usernomdeguerre 对演讲中关于模型未表达的语言现象部分表示兴趣，并希望演讲能更深入探讨这些遗漏的定义及其成因。另一位评论者 jdw64 询问是否能在仅 8GB 显存的设备上复现该训练过程。

**标签**: `#language models`, `#machine learning`, `#open source`, `#software engineering`, `#AI education`

---

<a id="item-tech-news-13"></a>
### [Simon Willison 用 OpenAI Skydive 语音控制 Bambu Studio 完成 3D 打印](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 7.0/10

Simon Willison 在 macOS 上使用 OpenAI 的 Skydive 语音控制工具驱动 Bambu Studio，通过口述描述一个简单 3D 对象，由系统完成建模并直接发送至 3D 打印机。他将这一体验称为自己迄今最具 Tony Stark 式 Jarvis 风格的交互。该演示展示了语音、生成式建模与物理制造之间的端到端工作流，但目前仅为个人博客中的实际体验记录，并非已发布的正式产品能力。

rss · Simon Willison · 12月30日 01:28

**「背景说明」** Bambu Studio 是一款面向 Bambu Lab 3D 打印机的切片与打印管理软件，通常需要用户在图形界面中手动建模或导入模型、配置切片参数并发送打印任务。Skydive 是 OpenAI 推出的语音控制工具，允许用户通过自然语言指令操作计算机上的应用程序。将两者结合，意味着用户可以跳过传统的手动建模与界面操作环节，直接用语音描述需求并触发后续的建模与打印流程。

**「实际影响」** 对于 3D 打印用户和开发者而言，这一演示表明语音控制工具已能跨越软件界面操作，直接衔接生成式建模与物理制造环节。如果类似工作流得到更广泛验证，可能降低 3D 打印的使用门槛，使非专业用户也能通过自然语言完成从设计到打印的全流程。不过，目前该体验仅基于 Simon Willison 的个人博客记录，尚无独立验证或公开发布的工具链支持。

**标签**: `#voice-control`, `#generative-ai`, `#3d-printing`, `#ai-workflows`, `#openai`

---

<a id="item-tech-news-14"></a>
### [微信 Windows 端 wcprobe.dll 被指含 113 项设备检查](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

X 平台用户披露，微信 Windows 端内嵌的设备检查模块 wcprobe.dll 被指在多项交互与后台节点生成采集记录，涉及 113 项检查维度。采集范围覆盖本机进程及部分命令行参数、Wi-Fi 与邻居表等网络信息、跨进程 TCP 连接记录、硬件序列号与外设信息、键鼠输入特征及空闲时长，以及远程桌面、远控软件、界面自动化和虚拟机、调试器、内存完整性校验。触发场景包括登录、加好友、发朋友圈、拆红包前及发消息、截图、折叠聊天等操作，另含空闲与定时完整检查机制。该披露为未经官方核实的社交媒体信息，相关记录的隐私边界与合规性仍有待官方进一步说明与核验。

telegram · zaihuapd · 12月29日 09:06

**「背景信息」** 微信是腾讯开发的多功能即时通讯与社交应用，官方称其用户超过十亿，支持免费聊天、高清语音视频通话、朋友圈及移动支付等功能。Windows 端微信可通过官方渠道下载，支持 Windows 7 及以上系统的 64 位与 32 位版本，其中 32 位仅支持旧版本且不再更新，移动端 App 用于扫码登录。wcprobe.dll 作为微信 Windows 客户端的内嵌模块，此前已在开源社区项目 deepin-wine-wechat-arch 的 GitHub Issue \#239 中被提及，表明该文件在 Wine 兼容层运行微信的环境中同样存在。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wechat.com/ru/">WeChat — связывает более 1 миллиарда пользователей</a></li>
<li><a href="https://github.com/vufa/deepin-wine-wechat-arch/issues/239">wcprobe . dll · Issue #239 · vufa/deepin-wine- wechat -arch · GitHub</a></li>
<li><a href="https://softradar.com/wechat/">Download WeChat for Windows 11, 10, 7, 8/8.1 (64 bit/32 bit)</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#reverse-engineering`, `#software-engineering`, `#technology-industry`

---

<a id="item-tech-news-15"></a>
### [SpaceX 向 FCC 申请部署 605 颗 Lunarlink 月球通信卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交申请，计划部署名为 Lunarlink 的月球卫星通信系统，共包含 605 颗卫星。其中 288 颗部署在月球轨道以覆盖月面，317 颗部署在地月空间，为星舰等航天器提供通信中继。环月部分设有最多 10 个轨道层，高度在 300 至 1800 公里之间，并将在 300 公里以下增设高分辨率月面成像专用层。卫星单颗约 2500 公斤、设计寿命 5 年，由星舰发射部署，主要通过光学链路回传并互联星链网络，依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。该申请目前仍为提案，尚未进入实际部署阶段。

telegram · zaihuapd · 12月29日 16:39

**「背景」** SpaceX 此前已通过星链（Starlink）系统积累了大规模低轨卫星通信网络的建设与运营经验，此次 Lunarlink 申请被视为将类似架构延伸至地月空间的延伸计划。据多家媒体报道，SpaceX 于 12 月 28 日向 FCC 提交了 Lunarlink 非静止轨道（NGSO）卫星系统的申请文件，旨在为月球表面及往返地月航天器提供通信、导航和成像服务。

**「影响」** 若获 FCC 批准，Lunarlink 将为月球表面任务提供通信基础设施，支持月球车遥控、月面导航和载人航天器数据传输等应用。该系统依赖星舰进行发射部署，因此其落地进度与星舰的发射能力直接相关。SpaceX 计划在 300 公里以下增设高分辨率月面成像专用层，这意味着系统除通信外还承担对月面观测的职能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li><a href="https://www.youtube.com/watch?v=CyFn53OoxUU">SpaceX Just Filed for Internet on the Moon: Inside Lunarlink - YouTube</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting...</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605... | ZeroHedge</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Lunarlink`, `#satellite communications`, `#Starship`, `#space infrastructure`

---

<a id="item-tech-news-16"></a>
### [美国监管机构将特斯拉电子门把手调查扩大至约 370 万辆](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

美国国家公路交通安全管理局于 12 月 28 日将 2025 年 9 月启动的初步评估升级为工程分析，涉及约 370 万辆特斯拉 Model S、X、3、Y 和 Cybertruck。该机构已收到 34 起电子门把手失效投诉，其中 29 起称乘员被困，另有 1 起受伤。监管机构披露，高压系统断电后车门把手和门锁仅依赖 12V 电池供电，电池没电时车主需用跨接启动线外接供电才能进入车辆。

telegram · zaihuapd · 12月30日 00:05

**「调查升级与断电依赖 12V 电池」** 此次工程分析由 2025 年 9 月启动的初步评估升级而来，覆盖特斯拉五款车型。监管机构指出，高压系统断电后车门把手和门锁仅靠 12V 电池供电，电池没电时车主只能用跨接启动线外接供电才能进入；车内虽有机械释放杆，找不到或不会使用的人仍有被困风险。

**「车主需了解机械释放与应急供电」** 涉及车辆车主应了解车内机械释放杆的位置和使用方法，并在 12V 电池没电时准备跨接启动线以应急进入车辆。监管机构此次升级调查意味着电子门把手在断电条件下的可靠性问题可能引发进一步的召回或整改措施。

**标签**: `#汽车安全`, `#特斯拉`, `#电子门把手`, `#监管调查`, `#硬件安全`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 云 TPU 后端发布：图像与视频生成](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但其推理栈此前主要面向 GPU。Google 与 Inferact 团队希望让 vLLM-Omni 的扩散模型服务栈也能在 Cloud TPU 上运行，并匹配其现有模型覆盖范围。

**「方案」** 团队发布了 vllm-omni-torchtpu 0.34.0 包，作为 vLLM-Omni 的 out-of-tree 平台插件，底层依赖 vllm-torchtpu-core 提供 TPU 平台支持。vLLM-Omni 的扩散引擎、workers、model runner、调度器和 OpenAI 兼容 API 服务器无需修改即可在 TPU v7x（Ironwood）上运行，插件负责提供 TPU 注意力、Pallas 内核和分布式设置。该版本验证了 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族的图像与视频模型，涵盖文生图、图像编辑、文生视频、图像转视频和 VACE 等任务，其中部分模型通过 PR CI 测试，其余在 nightly 测试中验证。推理加速依赖 Pallas 注意力内核（默认扩散注意力后端，PyTorch SDPA 作为回退）、针对 Wan 的融合 QK-norm 和 RoPE 内核，以及可选的 torch.compile 编译（FLUX、Qwen-Image 和 Wan 支持，LTX-2 在路线图中）。并行方面支持单主机最多 8 个 TPU v7x 设备，提供张量并行、CFG 并行、Ulysses 序列并行和 Ring attention 四种维度，多主机服务尚未支持。TPU 在首次遇到新分辨率、帧数或步数时编译模型，因此测量延迟前需发送预热请求。CI 和 nightly 测试将输出与 diffusers 参考结果进行验证。

**「启示」** 该发布标志着 vLLM-Omni 的多模态扩散推理栈首次在 Cloud TPU 上可用，通过插件架构实现了模型代码零修改迁移，但目前仍限于单主机部署且缺乏实测性能数据。

**标签**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#parallelism`, `#release engineering`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [2026 年预测市场回顾与 2027 年展望](https://www.cnbc.com/2026/12/29/what-2027-has-in-store-for-prediction-markets.html) ⭐️ 8.0/10

CNBC 回顾 2026 年预测市场行业发展：交易量增长主要由体育和组合合约驱动，同时行业面临首批内幕交易刑事指控及联邦与州监管权之争。2027 年行业可能面临最高法院裁决和国会加强监管。

rss · CNBC Finance · 12月29日 14:51

**「背景」** 预测市场允许用户对事件结果进行交易，美国商品期货交易委员会（CFTC）目前是联邦层面的主要监管机构，但各州主张对体育类事件合约拥有监管权，认为其属于赌博范畴。

**「影响」** Kalshi 和 Polymarket 等主要平台可能面临国会听证和更严格的合约审查，而 CFTC 新规则可能导致更多与战争、死亡及言论相关的合约被暂停或下架。

**标签**: `#prediction markets`, `#regulatory policy`, `#financial markets`, `#sports betting`, `#CFTC regulation`

---

<a id="item-finance-news-2"></a>
### [2027 年国家补贴政策公布，住宅电梯更新和清洁机器人纳入支持范围](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部近日印发通知，经国务院同意，部署 2027 年设备更新和消费品以旧换新政策，总体延续 2026 年支持内容。政策支持住宅电梯更新和老旧小区加装电梯，并首次明确将家庭清洁机器人购置纳入消费品以旧换新范围。

telegram · zaihuapd · 12月29日 11:22

**「政策背景」** 该政策是 2026 年设备更新和消费品以旧换新政策的延续，2027 年支持范围总体保持不变。

**标签**: `#China fiscal policy`, `#consumer subsidies`, `#equipment upgrades`, `#clean technology`, `#housing and infrastructure`

---

<a id="item-finance-news-3"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并部署 9 项发展指标、5 个重点任务、7 个重大工程和 6 方面保障措施。规划明确建设改造地下管网 77 万公里，同时补强综合交通和停车设施，完善供水供热及无障碍适老化设施，强化燃气、排水防涝和道路桥梁等领域安全韧性建设。

telegram · zaihuapd · 12月29日 15:00

**「政策背景」** “十五五”规划指 2026—2030 年的国家发展规划，城市基础设施涵盖地下管网、交通、供水供热等市政公共设施。

**标签**: `#城市基础设施`, `#公共政策`, `#基础设施投资`, `#住房与城乡建设`, `#十五五规划`

---
{% endraw %}
