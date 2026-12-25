---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 31 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [anacron 上游自 2025 年 12 月起存在后门](#item-tech-news-1) ⭐️ 9.0/10
2. [Arm Hackintosh 实现 AMD RDNA3 GPU 的 Metal 驱动支持](#item-tech-news-2) ⭐️ 8.0/10
3. [研究人员利用 TLS 漏洞实现 AirDrop 零点击攻击链](#item-tech-news-3) ⭐️ 8.0/10
4. [黄仁勋称英伟达将转型为前沿 AI 模型公司](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI 为 ChatGPT 和 Codex 推出声音生成功能](#item-tech-news-5) ⭐️ 8.0/10
6. [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作能力](#item-tech-news-6) ⭐️ 8.0/10
7. [美国收紧对华芯片出口限制，二手英伟达 AI 芯片出现积压](#item-tech-news-7) ⭐️ 8.0/10
8. [荷兰法院下令 Meta 在荷兰停售智能眼镜](#item-tech-news-8) ⭐️ 7.0/10
9. [Show HN: 用 AI 辅助 3D 重建 5.3 公里柏林墙及 1984 年涂鸦](#item-tech-news-9) ⭐️ 7.0/10
10. [新技术可在 1 小时内用少量血液诊断四种致命疾病](#item-tech-news-10) ⭐️ 7.0/10
11. [dbshare.town 利用 AT Protocol 实现 SQLite 数据库去中心化共享](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI 将于 2027 年 1 月 15 日停止支持 Intel Mac 版 ChatGPT 和 Codex](#item-tech-news-12) ⭐️ 7.0/10
13. [Claude Code Projects 支持项目间互相发消息](#item-tech-news-13) ⭐️ 7.0/10
14. [TrendForce 预测三星 2027 年 HBM 营收份额升至 40%，超越 SK 海力士](#item-tech-news-14) ⭐️ 7.0/10
15. [微软计划为 Windows 11 引入原生 NVMe 驱动，服务器测试读取提升约 34%](#item-tech-news-15) ⭐️ 7.0/10

**财经新闻**
1. [路透社：追觅搁置赴港 IPO 并转向京东纾困](#item-finance-news-1) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [anacron 上游自 2025 年 12 月起存在后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

上游 anacron 自 2025 年 12 月起被植入后门，影响版本 2.3-46 至 2.3-53。该后门已随包进入 Debian testing/sid、Ubuntu 26.10 和 Kali Linux。社区分析指出其载荷从 /tmp 读取文件，并构成本地提权风险。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景与影响范围」** anacron 是用于处理机器休眠期间错过的 cron 任务的 Linux 定时任务工具。社区核查显示，Debian stable（如 trixie）仅包含 2.3-43，因此不受影响；但 Debian testing/sid、Ubuntu 26.10、Kali Linux 以及部分 Debian testing live 镜像已包含受影响版本。

**「影响与处置建议」** 受影响用户应检查系统中的 anacron 版本是否为 2.3-46 至 2.3-53，并优先升级或回退到未受影响版本。管理员还可按社区建议扫描 /tmp 中相关 anacron 文件，以确认是否存在已投放载荷。

**「社区讨论要点」** 社区讨论集中在受影响版本范围、载荷为何从 /tmp 读取，以及如此大的改动为何被合并。dathery 指出 Debian stable 不受影响，而 Ubuntu 26.10 和 Kali Linux 确实发布了受影响包；shmulc 则补充称 anacron 会为文件添加邮件头，因此简单按 4096 字节查找可能漏检。

<details><summary>参考链接</summary>
<ul>
<li>Backdoor found in anacron code that reached Debian testing, Ubuntu 26.10 and Kali | Global Eye 24</li>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>
<li>Backdoor in Anacron 2.3-46 through 2.3-53 Allows Hidden Root Execution on Debian and Ubuntu (CVE-2026-159651)</li>

</ul>
</details>

**标签**: `#supply-chain security`, `#open source`, `#Linux packages`, `#system administration`, `#vulnerability analysis`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh 实现 AMD RDNA3 GPU 的 Metal 驱动支持](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

开发者 Jeff Geerling 成功在基于 Arm 的 Hackintosh 上运行 macOS，并通过自研 Metal 驱动实现了对 AMD RDNA3 GPU 的支持。该项目填补了 Apple 转向自研 Arm 芯片后 Hackintosh 生态中的 GPU 兼容性空白，展示了逆向工程和驱动开发方面的技术突破。该成果在 Hacker News 上获得 431 分和 207 条评论，反映了社区对该技术进展的高度关注。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Apple 自 M1 芯片起全面转向自研 Arm 架构，并逐步停止对 Intel Mac 的支持，导致传统 Hackintosh 社区长期面临硬件兼容性困境，尤其是 GPU 驱动支持几乎停滞。此前 Hackintosh 主要依赖 Intel 平台及开源驱动方案，Apple 转向自研芯片后，社区普遍认为这一领域已无发展空间。

**「影响」** 该项目的成功表明，即使在 Apple 封闭生态下，仍有可能通过逆向工程为第三方 GPU 实现 Metal 驱动，为 Hackintosh 社区提供了新的技术路径。不过，由于需要针对特定 GPU 架构进行深度定制，该方案的通用性和可维护性仍有待验证。

**「社区讨论」** 社区成员 steelbrain 建议开发者将新驱动与其开源的 metal2vulkan Metal 一致性测试套件进行对比验证，以检验驱动的兼容性水平。另一位用户 orthogonal\_cube 表示曾认为 M1 Mac 的推出意味着 Hackintosh 的终结，但很高兴看到这一领域仍有延续的可能，同时指出实现成本可能远高于以往。

**标签**: `#Hackintosh`, `#Arm`, `#AMD RDNA3`, `#Metal driver`, `#macOS`

---

<a id="item-tech-news-3"></a>
### [研究人员利用 TLS 漏洞实现 AirDrop 零点击攻击链](https://calif.io/research/airdrop) ⭐️ 8.0/10

安全研究人员披露了一条完整的零点击 AirDrop 攻击链，其起点是一个 TLS 漏洞，并结合了一个 PDF 漏洞。报道还提到存在沙箱逃逸，使攻击者可能在未获用户交互的情况下影响 iOS 设备。该研究对 iOS 沙箱防护和 Lockdown Mode 的实际效果提出了质疑。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景概念」** AirDrop 是苹果设备之间用于近距离文件传输的协议。零点击攻击指受害者在未点击、未确认任何提示的情况下被利用，因此这类攻击链尤其值得关注，因为它绕过了通常依赖用户交互的防线。

**「影响与兼容性」** 对 iOS 用户而言，这条攻击链意味着即使不主动接受文件，也可能面临风险。Lockdown Mode 可要求用户先确认接收文件，但报道指出伪造身份仍可生效，请求甚至可能伪装成来自本机或联系人，因此该模式并不能完全消除相关风险。

**「社区讨论」** 社区讨论集中在 iOS 沙箱与 PDF 漏洞的组合上。有评论质疑 iOS 为何频繁出现此类 PDF 漏洞，并认为将 AirDrop 攻击与 PDF 攻击结合尤其危险；另一条评论则追问研究人员是否已将包括沙箱逃逸在内的三个关键 iOS 漏洞披露给苹果。这些属于评论者观点，不能替代研究披露本身。

**标签**: `#security research`, `#iOS exploitation`, `#AirDrop vulnerability`, `#TLS bug`, `#sandbox escape`

---

<a id="item-tech-news-4"></a>
### [黄仁勋称英伟达将转型为前沿 AI 模型公司](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

据 Hacker News 转载的报道，黄仁勋表示英伟达将转型为前沿 AI 模型公司，并可能通过硬件即服务模式保留芯片控制权。该报道尚未得到独立验证，具体模型、版本、交付时间和商业条款也均未披露。讨论主要围绕英伟达与云服务商及 AI 实验室之间的客户竞争、机器人推理基础设施，以及前沿模型人才短缺展开。

hackernews · theanonymousone · 12月24日 11:33 · [社区讨论](https://news.ycombinator.com/item?id=51036170)

**「背景」** 英伟达长期以来主要向 AI 实验室、云服务商和其他客户销售 GPU 及计算基础设施，而 OpenAI、Anthropic 等公司则是其重要客户和算力采购方。若英伟达直接开发前沿模型，其角色将从芯片供应商转变为模型竞争者，可能同时面对客户和供应商关系的变化。

**「潜在影响」** 对现有 GPU 客户而言，英伟达若同时开发前沿模型，可能引发关于算力采购、模型竞争和供应链控制权的冲突；机器人部署方则可能关注本地推理硬件、低延迟、断网连续运行和安全需求。相关影响仍取决于报道所述战略是否真正落地，以及英伟达能否获得训练前沿模型所需的人才。

**「社区讨论」** 部分评论认为，英伟达进入前沿模型领域可能给 OpenAI 和 Anthropic 带来更多竞争，但也会使其与现有客户直接竞争，并联想到 3dfx 最终被英伟达低价收购的历史。另一部分讨论则指出，机器人场景可能需要部署在工厂内的推理硬件，以满足延迟、安全和运行连续性要求；也有人认为，前沿模型公司面临的最大障碍是稀缺的模型训练人才。

**标签**: `#artificial intelligence`, `#Nvidia`, `#machine learning infrastructure`, `#robotics`, `#technology industry`

---

<a id="item-tech-news-5"></a>
### [OpenAI 为 ChatGPT 和 Codex 推出声音生成功能](https://deploymentsafety.openai.com/sound) ⭐️ 8.0/10

OpenAI 为 ChatGPT 和 Codex 推出声音生成功能，可按文字描述生成音效、环境声、器乐和语音，向 Go 及以上付费方案开放。功能由新训练的模型驱动，不支持编辑已有录音。安全方面，系统在生成前后各设一道审查，并为音频嵌入谷歌 DeepMind 的 SynthID 水印。OpenAI 称，自残和性内容类的综合拦截率最低，分别为 96.3% 和 96.6%。

telegram · zaihuapd · 12月24日 04:16

**「背景」** 根据 OpenAI 帮助中心说明，声音生成已在全球所有付费 ChatGPT 方案的网页版和桌面版上线，对符合条件的用户默认启用；在 ChatGPT 中需开启 Work 并启用更高推理能力。OpenAI 的 Sound System Card 进一步说明，生成前会检查用户请求，包括转写内容以及对声音或音效的指示，以拦截违规请求。

**「影响」** 符合条件的付费用户可在 ChatGPT 和 Codex 中直接通过文字描述生成音频，但该功能不支持编辑已有录音；使用前需注意生成前后的安全审查以及 SynthID 水印对音频来源标识的影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound/sound.pdf">Sound System Card</a></li>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#audio generation`, `#AI safety`, `#ChatGPT`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [腾讯混元开源 Hy4.1 flash，强化办公与电脑操作能力](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 8.0/10

腾讯 Hy 团队于 12 月 24 日发布并开源 Hy4.1 flash 模型，采用总参数 2200 亿、每 token 激活 120 亿的 MoE 架构，支持图文输入和 100 万 token 上下文。模型重点补强办公、前端开发和电脑操作能力，在 OSWorld 2.1 上达到 74.9% 任务成功率，较 Hy4 flash 提升 6.8 个百分点。定价与 Hy4 flash 持平，旗舰 Hy4 同步更新，减少过度思考、更省 token，价格不变。

telegram · zaihuapd · 12月24日 07:34

**「背景」** Hy4.1 flash 是腾讯混元 Hy4 flash 的升级版本，延续了 MoE 架构以高性价比处理大规模模型推理的思路。OSWorld 2.1 是衡量模型在真实电脑操作环境中完成任务能力的基准测试，此次提升直接反映了模型在电脑操作场景中的改进。

**「影响」** 对于依赖 AI 智能体进行办公自动化和电脑操作的用户，Hy4.1 flash 在保持定价不变的前提下提升了任务成功率，可能降低实际使用中的失败重试成本。开源发布意味着开发者可以自行部署和微调该模型，但需注意其 2200 亿总参数的规模对本地部署的硬件要求较高。

**标签**: `#腾讯混元`, `#开源大模型`, `#MoE架构`, `#AI智能体`, `#办公自动化`

---

<a id="item-tech-news-7"></a>
### [美国收紧对华芯片出口限制，二手英伟达 AI 芯片出现积压](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 8.0/10

美国国会本周通过新的 AI 芯片出口管制法案后，二手英伟达芯片市场出现积压，部分转售商手中的芯片无法合法出口。转售平台 GPU Mart 创始人 Jack Duhamel 称市场遭遇“供应冲击”。与此同时，机构投资者和养老基金持有以这些 GPU 为抵押的数十亿美元债务，但分析人士认为影响不会外溢，因为二手市场年交易额估计仅约 10 亿美元。

telegram · zaihuapd · 12月25日 02:17

**「美国国会通过 AI 芯片出口管制法案」** 美国众议院于 12 月 21 日推进一揽子先进 AI 芯片出口管制法案，旨在限制中国获取相关技术，并将法案送交总统签署。新法律禁止最先进 AI 芯片出口至中国及其他受关注国家，对较不强大的芯片则由商务部审批销售。

**「GPU 抵押融资面临贬值风险」** 英伟达 GPU 已成为华尔街 AI 融资的重要抵押品，CEO 黄仁勋正推动以 GPU 作为长期抵押品撬动 5000 亿美元融资。二手市场积压和出口管制可能压低 GPU 转售价值，使以 GPU 为抵押的债务面临回收困难的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/21/nx-s1-6087207/congress-nvidia-china-export-control-bill">Congress just made it harder to sell Nvidia chips to China ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html">House passes AI export control bills amid Nvidia scandal fallout</a></li>
<li><a href="https://www.benzinga.com/Opinion/26/10/62410350/nvidia-gpu-become-wall-street-collateral-as-ai-financing-expands">Nvidia GPUs Become Wall Street Collateral As AI Financing ...</a></li>
<li><a href="https://www.cnbc.com/2026/08/11/nvidia-ai-funding-jensen-huang-china-risk.html">Nvidia $500B AI funding: Jensen Huang’s plan faces China risk</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#export controls`, `#Nvidia`, `#technology industry`, `#secondary markets`

---

<a id="item-tech-news-8"></a>
### [荷兰法院下令 Meta 在荷兰停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

荷兰法院已下令 Meta 在荷兰停止销售其智能眼镜，引发了关于隐私、隐蔽拍摄以及摄像头消费设备监管的讨论。法院认为，佩戴 Meta 眼镜会使旁人难以判断普通眼镜是否正在录像，并需要检查设备是否亮起 LED 指示灯。讨论还涉及公共场所拍摄、隐蔽摄像头以及不同监控技术受到的监管差异。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「争议焦点」** 智能眼镜通常配备摄像头和麦克风，并通过指示灯提示正在录像，因此其隐私争议集中在旁观者能否识别拍摄行为，以及公共场所拍摄是否应受到更严格限制。

**「社区讨论」** 有评论认为，商店橱窗、手机口袋摄像头等同样可能拍摄公众，因此应说明为何智能眼镜受到特殊对待；也有评论指出，荷兰法律已禁止在公共场所使用隐蔽摄像头偷拍陌生人，未经同意发布相关内容还可能承担民事责任。

**标签**: `#smart glasses`, `#privacy`, `#surveillance`, `#consumer technology`, `#regulation`

---

<a id="item-tech-news-9"></a>
### [Show HN: 用 AI 辅助 3D 重建 5.3 公里柏林墙及 1984 年涂鸦](https://mackgrenfell.com/berlin-wall) ⭐️ 7.0/10

开发者 mackgrenfell 发布了一个 AI 辅助的 3D 重建项目，将 5.3 公里的柏林墙及其 1984 年时期的涂鸦以三维形式呈现。该项目在 Hacker News 上引发了关于数字保存与重建保真度的讨论，部分用户认为涂鸦重建相比原始照片有所简化，丢失了原有的细节与质感。

hackernews · mektrik · 12月24日 11:07 · [社区讨论](https://news.ycombinator.com/item?id=51035998)

**「背景」** 柏林墙于 1961 年至 1989 年间分隔东西柏林，其墙面涂鸦是冷战时期重要的文化符号。数字保存技术近年来被广泛用于历史遗迹的三维重建，AI 辅助建模则进一步降低了大规模历史场景重建的技术门槛。

**「社区讨论」** 多位用户肯定了项目的规模与创意，但指出涂鸦重建相比原始照片存在简化问题，丢失了原有的丰富细节与质感。有用户建议在可行处直接投影原始照片以保留真实感，也有用户受此启发希望为印度被毁神庙创建类似重建项目。

**标签**: `#3D modeling`, `#digital preservation`, `#AI-assisted creation`, `#historical reconstruction`, `#community project`

---

<a id="item-tech-news-10"></a>
### [新技术可在 1 小时内用少量血液诊断四种致命疾病](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

这项技术利用微米级“Janus”颗粒的布朗运动来识别疾病生物标志物：当颗粒结合到外泌体时，其旋转速度会减慢，从而通过荧光检测推断疾病信息。该方法据称可在约 1 小时内诊断四种致命疾病，且所需血液量很少。社区讨论认为其原理具有可行性，但目前仍属于研究阶段，尚不清楚其准确性、规模化能力以及与现有检测方法的比较结果。

hackernews · giuliomagnifico · 12月24日 10:20 · [社区讨论](https://news.ycombinator.com/item?id=51035653)

**「技术背景」** Janus 颗粒是一面金属涂层、另一面荧光标记的微米级颗粒，只有在特定朝向时才可见，因此可用于观察颗粒的旋转状态。外泌体是细胞释放的脂质囊泡，可携带细胞信号，也可作为疾病相关生物标志物。该技术通过检测颗粒与外泌体结合后旋转速度的变化来推断疾病信息。

**「潜在影响」** 如果后续验证成立，这项技术可能为快速、少量血液的疾病筛查提供一种新路径，尤其适合需要快速识别多种疾病标志物的场景。但目前仍需关注其检测准确性、样本需求、规模化生产以及与现有诊断方法的对比结果，不能将其视为已广泛可用的临床技术。

**「社区讨论」** 有评论指出，该技术利用 Janus 颗粒结合外泌体后旋转变慢的原理，并链接了相关研究，认为其是“合法的技术”。也有评论质疑“少量血液”是否真的重要，认为如果 10 毫升血液能带来更准确、更全面的结果，用户可能更愿意接受。还有评论将其与 Theranos 类比，并询问该技术能否扩展到四种疾病之外的更多检测。

**标签**: `#biotechnology`, `#medical diagnostics`, `#nanotechnology`, `#machine learning applications`, `#research`

---

<a id="item-tech-news-11"></a>
### [dbshare.town 利用 AT Protocol 实现 SQLite 数据库去中心化共享](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 7.0/10

Alex Garcia 的 dbshare.town 项目利用 AT Protocol（支撑 Bluesky 的协议）实现 SQLite 数据库的去中心化共享。在 Simon Willison 的 Datasette Advent Day 24 视频中，Alex 演示了该项目的运作方式、与 Datasette Lite 的集成，以及如何通过 AT Protocol 使服务运营者无需自行托管任何共享文件。

rss · Simon Willison · 12月24日 22:58

**「背景」** AT Protocol 是 Bluesky 社交网络所依赖的去中心化协议，支持用户以分布式方式发布和同步数据。Datasette Lite 是 Datasette 生态中的轻量级组件，用于在浏览器中运行和展示 SQLite 数据库。将两者结合意味着 SQLite 数据库可以通过 AT Protocol 的联邦机制进行分发，而非依赖单一中心化服务器存储文件。

**「影响」** 对于需要在去中心化环境中分发 SQLite 数据库的开发者而言，dbshare.town 提供了一种无需自建文件托管基础设施的方案。Alex 作为服务运营者无需托管共享文件，降低了基础设施成本，同时用户仍可通过 AT Protocol 网络获取数据库内容。

**标签**: `#sqlite`, `#datasette`, `#at-protocol`, `#open-source`, `#decentralized-web`

---

<a id="item-tech-news-12"></a>
### [OpenAI 将于 2027 年 1 月 15 日停止支持 Intel Mac 版 ChatGPT 和 Codex](https://9to5mac.com/2026/12/23/openai-is-dropping-intel-mac-support-for-chatgpt-and-codex-next-month/) ⭐️ 7.0/10

OpenAI 宣布，自 2027 年 1 月 15 日起停止对 Intel 芯片 Mac 上的 ChatGPT 桌面应用、Codex CLI 和 Codex IDE 扩展提供官方支持。现有安装不会被禁用，但此后发布的更新版本不再保证兼容性或提供修复。使用 Apple 芯片 Mac 却运行 Intel 版应用的用户可改装原生版本。

telegram · zaihuapd · 12月24日 07:00

**「背景说明」** Apple 自 2020 年起逐步以自研 Apple 芯片取代 Intel 处理器，macOS 应用生态也随之向 Apple 芯片原生版本迁移。OpenAI 此次停止对 Intel Mac 版 ChatGPT 和 Codex 的官方支持，是这一平台迁移在 AI 开发工具领域的延续。

**「影响与行动建议」** 仍在 Intel Mac 上使用 ChatGPT 桌面应用、Codex CLI 或 Codex IDE 扩展的软件工程师需注意，官方支持终止后新版本可能出现兼容性问题且不再获得修复。建议在 2027 年 1 月 15 日前评估迁移计划；使用 Apple 芯片 Mac 的用户应改装原生版本以继续获得官方支持。

**标签**: `#OpenAI`, `#ChatGPT`, `#Codex`, `#Intel Mac`, `#software compatibility`

---

<a id="item-tech-news-13"></a>
### [Claude Code Projects 支持项目间互相发消息](https://x.com/ClaudeDevs/status/2135828462955081861) ⭐️ 7.0/10

Claude Code Projects 新增项目间互相发消息功能，用户可以让 Claude 向另一个项目发送消息，并将结果带回当前对话。每个项目拥有独立上下文，适合将任务委托给其他项目并保持上下文隔离。该功能面向 Pro、Max 和 Ultra 用户开放。

telegram · zaihuapd · 12月24日 09:31

**「背景说明」** Claude Code Projects 是 Claude Code 中用于组织项目工作的方式，每个项目可维护独立上下文。此前用户主要在单个项目内完成任务；此次新增的项目间消息能力，使任务可以在不同项目之间委托和传递结果。

**「对使用者的影响」** 对于需要拆分任务或让多个项目协作的 Claude Code 用户，这一功能提供了更直接的项目间委托方式，同时避免将其他项目的上下文带入当前对话。使用前需确认账号为 Pro、Max 或 Ultra 用户；目前公开信息未说明具体实现方式、消息格式或是否支持更多编排能力。

**标签**: `#Claude Code`, `#AI agents`, `#developer tools`, `#multi-agent workflows`, `#Anthropic`

---

<a id="item-tech-news-14"></a>
### [TrendForce 预测三星 2027 年 HBM 营收份额升至 40%，超越 SK 海力士](https://longbridge.com/en/news/309658257) ⭐️ 7.0/10

TrendForce 最新研究预测，三星 2027 年高带宽内存（HBM）营收份额将从 2026 年的 34% 升至 40%，重回第一；SK 海力士将从 45% 降至 32%，美光从 21% 升至 23%。三星的增长来自 HBM4 表现稳定、新平台放量、谷歌 ASIC 需求带动 HBM3e，叠加量价齐升。SK 海力士的 HBM4 价格与其他供应商存在差距，加上英伟达出货占比高，合约涨价受限。该预测为前瞻性判断，而非已确认的市场结果。

telegram · zaihuapd · 12月24日 12:17

**「背景」** HBM 是 AI 加速器的关键内存组件，三星、SK 海力士和美光是主要供应商。TrendForce 的预测与 Counterpoint Research 的数据一致，后者也预计三星 2027 年份额将升至 40%。KB Securities 引用 Counterpoint 的数据给出了按出货量份额的预测：三星 40%、SK 海力士 37%、美光 23%。

**「影响」** 若预测成真，三星将重新成为全球最大 HBM 供应商，对 AI 硬件供应链的供应商格局产生实质影响。SK 海力士因 HBM4 定价差距和英伟达出货占比高而合约涨价受限，其份额下滑值得关注。该预测为前瞻性判断，实际结果取决于 HBM4 量产稳定性、客户导入进度和合约定价谈判。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.koreatimes.co.kr/business/companies/20261221/samsung-forecast-to-overtake-sk-hynix-in-global-hbm-market-in-2027">Samsung forecast to overtake SK hynix in global HBM market in ...</a></li>
<li><a href="https://en.sedaily.com/market/2026/12/22/samsung-to-top-hbm-market-in-2027-with-40-percent-share-kb">Samsung to Top HBM Market in 2027 With 40% Share, KB Says</a></li>

</ul>
</details>

**标签**: `#HBM`, `#AI hardware`, `#semiconductor market`, `#memory industry`, `#supply chain`

---

<a id="item-tech-news-15"></a>
### [微软计划为 Windows 11 引入原生 NVMe 驱动，服务器测试读取提升约 34%](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 7.0/10

微软计划将原生 NVMe 驱动引入消费版 Windows 11，使 NVMe 存储读写跳过 SCSI 命令转换。在配备四块企业级 SSD 的服务器 4 KB 读取测试中，启用该驱动后每秒读取次数从约 1000 万增至 1340 万，提升约 34%。微软此前表示目标是在年内进入预览版，Windows Latest 了解到更多预览版可能在 2027 年 1 月支持，若延迟则为 2 月。

telegram · zaihuapd · 12月25日 01:28

**「技术背景」** Windows 传统存储路径通常通过 SCSI 命令转换处理 NVMe 设备，而原生 NVMe 驱动可让系统直接使用 NVMe 命令路径。微软在 Windows Server 2025 中已展示这一架构，官方公告称 4K 随机读取工作负载最高可提升 80% IOPS；相关报道还提到 60% 与 80% 的 IOPS 提升数据，但 Windows 11 支持目前仍主要处于测试阶段。

**「影响与兼容性」** 对使用 NVMe SSD 的 Windows 11 用户而言，若原生驱动进入预览版并最终发布，可能获得更高存储 IOPS 和更低 CPU 开销，但目前 34% 的提升仅来自四块企业级 SSD 的服务器 4 KB 读取测试，不能直接代表消费级设备或混合读写场景。预览版支持时间可能为 2027 年 1 月或 2 月，正式发布时间尚未确定。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wccftech.com/microsoft-is-bringing-native-nvme-support-to-windows-11-promising-faster-ssd-performance-lower-cpu-overhead-and-better-slc-caching/">Microsoft Is Bringing Native NVMe Support to Windows 11 ...</a></li>
<li><a href="https://eztoolset.com/native-nvme-i-o-path-in-windows-server-2025-and-windows-11-what-the-performance-boost-really-means/">Native NVMe in Windows Server 2025: Performance, Support, and...</a></li>

</ul>
</details>

**标签**: `#Windows 11`, `#NVMe storage`, `#operating systems`, `#performance optimization`, `#Microsoft`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [路透社：追觅搁置赴港 IPO 并转向京东纾困](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

路透社援引约 20 名知情人士称，追觅已搁置原定 2027 年赴港 IPO 计划，并因地方国资承诺收紧而遭遇流动性危机，最终转向京东纾困。

telegram · zaihuapd · 12月24日 10:17

**「背景」** 追觅扩张高度依赖地方国资，其旗下 Sky Factory 关联的 29 只基金中 23 只获地方政府参投，累计承诺出资 142 亿元投向 80 余家初创企业。

**「影响」** 报道显示追觅已陆续关停卫星、造车与航空业务，内部软件显示员工四个月内锐减约 1 万人至 1.3 万人。

**标签**: `#公司融资`, `#IPO`, `#地方国资`, `#企业扩张`, `#京东纾困`

---
{% endraw %}
