---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 35 条内容中筛选出 21 条重要资讯。

---

**科技新闻**
1. [NIST 更新后量子密码迁移指南：椭圆曲线算法 2027 年底禁用](#item-tech-news-1) ⭐️ 8.0/10
2. [Ladybird 浏览器引擎发布 Windows 版 Alpha](#item-tech-news-2) ⭐️ 8.0/10
3. [假日网站关闭清单：平台停机、安全事件与 AI 机器人攻击](#item-tech-news-3) ⭐️ 8.0/10
4. [RTX 40 系显卡免费开核：4050 变 4060](#item-tech-news-4) ⭐️ 8.0/10
5. [LLM 工作原理：直观且可视化的入门指南](#item-tech-news-5) ⭐️ 7.0/10
6. [Shrooms.md：为 AI 代理注入迷幻风格提示](#item-tech-news-6) ⭐️ 7.0/10
7. [CCC 演讲：终端模拟器如何通过转义序列泄露指纹](#item-tech-news-7) ⭐️ 7.0/10
8. [深入 USB-C 的复杂性：故障排查工具与兼容性挑战](#item-tech-news-8) ⭐️ 7.0/10
9. [密码学工程文化中的过度设计问题](#item-tech-news-9) ⭐️ 7.0/10
10. [IBM 停止为咨询部门多数岗位提供美国签证担保](#item-tech-news-10) ⭐️ 7.0/10
11. [Helen Toner 呼吁 Google 澄清 Gemini 模型权重是否被盗](#item-tech-news-11) ⭐️ 7.0/10
12. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-12) ⭐️ 7.0/10
13. [小米发布 Xiaomi-Robotics-2 具身模型](#item-tech-news-13) ⭐️ 7.0/10
14. [SpaceX 被指用 Anthropic 模型训练 Grok，访问被切断](#item-tech-news-14) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示官员倾向继续加息，部分人支持更大幅度](#item-finance-news-1) ⭐️ 9.0/10
2. [斯里兰卡将成为首个开通空中出租车观光业务的国家](#item-finance-news-2) ⭐️ 8.0/10
3. [市场监管总局发布外卖补贴规范十条](#item-finance-news-3) ⭐️ 8.0/10
4. [预测市场交易员对 2027 年利率前景看法分歧](#item-finance-news-4) ⭐️ 7.0/10
5. [淘宝闪购、美团因商户权限违规各被罚 200 万元](#item-finance-news-5) ⭐️ 7.0/10
6. [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](#item-finance-news-6) ⭐️ 7.0/10
7. [三星据报向苹果提出移动 DRAM 涨价 30%，一季度合约价或涨至多 21%](#item-finance-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [NIST 更新后量子密码迁移指南：椭圆曲线算法 2027 年底禁用](https://csrc.nist.gov/projects/crypto-transitions) ⭐️ 8.0/10

美国国家安全局等五家机构于 12 月 30 日发布联合声明，呼吁加速向后量子密码迁移；NIST 同日更新指南，将小于 384 位的椭圆曲线算法列为已弃用，并规定 2027 年 12 月 31 日后禁用。指南还指出 DSA、已弃用的 Diffie-Hellman 组和配对密码最脆弱，需立即缓解；RSA 等算法将在 2028 年底后弃用，并于 2032 年底后拟全面禁用。

hackernews · jacobedawson · 12月30日 22:47 · [社区讨论](https://news.ycombinator.com/item?id=51125724)

**「背景」** 后量子密码迁移旨在用能够抵抗量子计算机攻击的算法逐步替换 RSA 和椭圆曲线密码等现行公钥密码体系。NIST 此前已发布后量子密码标准，本次更新进一步明确了具体算法类别和分阶段淘汰时间表。

**「影响」** 依赖 SSH 密钥、JWT、TLS 或长期加密资产的系统团队需要尽快盘点所使用的算法，并优先处理 DSA、已弃用的 Diffie-Hellman 组和配对密码。小于 384 位的椭圆曲线算法应立即停止新增使用，以避免在 2027 年 12 月 31 日后失去合规支持。

**「社区讨论」** 部分 Hacker News 评论者认为，本次更新并非简单重复此前公告，而是给出了更具体的算法类别和算法级时间表；但也有人质疑 2028 年和 2032 年的期限是否过于乐观，并猜测相关机构可能在 1 月中旬公布更具体的内容。

**标签**: `#cryptography`, `#post-quantum security`, `#NIST standards`, `#software engineering`, `#infrastructure migration`

---

<a id="item-tech-news-2"></a>
### [Ladybird 浏览器引擎发布 Windows 版 Alpha](https://ladybird.org/posts/windows-alpha/) ⭐️ 8.0/10

Ladybird 浏览器引擎现已推出 Windows 版 Alpha 版本，为 Chromium 之外提供了一个独立开发的替代选择。该引擎支持共享内存渲染等嵌入能力，性能可与 Chrome 竞争，且不包含默认搜索交易或用户变现机制。社区讨论显示其在 macOS 上的内存占用在打开多个重度网站后约达 1.5GB，但关闭后内存会迅速回落。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个从零开始独立开发的浏览器引擎项目，旨在打破 Chromium 引擎在浏览器市场的主导地位。此前该项目已在 macOS 等平台运行，本次 Windows Alpha 版本将支持范围扩展到了更广泛的桌面用户。

**「影响」** 对于需要嵌入浏览器引擎的开发者而言，Ladybird 提供了共享内存渲染、良好 API 和合适的许可证，可能催生类似 Electron 或 Tauri 的 Ladybird 版本框架。有用户已将其作为终端图形框架的渲染后端使用。不过该引擎仍处于 Alpha 阶段，内存占用相对较高，且部分重度 Canvas 和 WebAssembly 场景的性能仍落后于 Chrome。

**「社区讨论」** 用户 gregsadetsky 报告在 macOS 上测试时发现部分重度 Canvas 绘制和 WebAssembly 音乐乐器场景比 Chrome 慢约 50-100ms，但认为一个从零开始且近期才启动的独立浏览器能达到此水平已非常令人印象深刻。用户 spapas82 实测内存占用：首次启动 112MB，访问 Google 后 204MB，播放 YouTube 视频后 570MB，打开 5-6 个重度网站后约 1.5GB，但关闭后内存迅速回落至 180MB。用户 oybng 注意到这是其首次启动后未立即发出外部请求的浏览器。用户 Rezo 认为 Ladybird 是首个在嵌入方面表现出色的非 Chromium 引擎。

**标签**: `#browser-engine`, `#open-source`, `#windows`, `#web-standards`, `#software-engineering`

---

<a id="item-tech-news-3"></a>
### [假日网站关闭清单：平台停机、安全事件与 AI 机器人攻击](https://www.adriankrebs.ch/blog/holiday-shutdowns/) ⭐️ 8.0/10

社区讨论围绕假日期间网站关闭现象展开，并记录了真实的安全事件、平台停机和大规模自动化扫描活动。DigitalOcean Paperspace 自 12 月 22 日起自愿关闭整个平台，仅保留落地页，理由是调查“可疑活动”；Hanseatic Bank 自 12 月 21 日起以“维护”为由暂停在线银行服务，九天后才披露网络事件。同时，自 12 月 25 日上午 10 点起，大量 AI 机器人攻击从德国、荷兰、洛杉矶、阿什本、俄罗斯、泰国等地的数据中心持续扫描小网站的开放 API 端点、尝试注册账户并测试表单漏洞。

hackernews · hubraumhugo · 12月30日 10:37 · [社区讨论](https://news.ycombinator.com/item?id=51117176)

**「背景」** 假日期间网站关闭通常涉及计划性维护或安全响应，但本次讨论显示，部分平台因安全调查而采取全面停机措施，且停机持续时间远超常规维护窗口。与此同时，AI 驱动的自动化攻击在假日期间持续运行，使小型网站面临 24/7 的扫描和渗透压力。

**「影响」** 受影响用户和开发者需注意：DigitalOcean Paperspace 的控制台和 API 访问在停机期间被禁用，即使订阅客户也无法使用；Hanseatic Bank 客户在此期间无法访问在线银行服务，且银行最初未透明披露原因。小型网站运营者应预期 AI 机器人攻击在假日期间不会停止，需加强 API 端点和表单的安全防护。

**「社区讨论」** 社区成员对平台停机原因和危机沟通方式表达了不同看法。srvmshr 质疑 DigitalOcean Paperspace 以“可疑活动”为由停机八天是否合理，认为没有实际 outage 却全面关闭平台难以理解；quietfox 批评 Hanseatic Bank 以“维护”为由掩盖网络事件，导致客户感到服务糟糕且不透明；dzink 报告了大规模 AI 机器人攻击的持续性和来源分布；jrg\_ 预测网站可能因无法应对 24/7 攻击而开始将正常运行时间匹配到营业时间。

**标签**: `#cybersecurity`, `#infrastructure`, `#web operations`, `#automated attacks`, `#AI systems`

---

<a id="item-tech-news-4"></a>
### [RTX 40 系显卡免费开核：4050 变 4060](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

开源工具 nv-uefi-unlocker 在 UEFI 阶段修改临时寄存器，唤醒 RTX 40 系显卡中被软件屏蔽的计算单元，无需刷写 VBIOS 或硬件改卡。社区实测显示 RTX 4050 移动版核心数增加 20% 至 3072 个，跑分提升 13%；RTX 4080 可解锁追平 4080 Super，RTX 4090 核心增至 16896 个。解锁在断电后恢复原厂状态，无法绕过物理熔断，显存规格不变，且需调整安全启动设置。

telegram · zaihuapd · 12月31日 00:00

**「技术背景」** NVIDIA 在部分 RTX 40 系显卡上通过软件屏蔽部分计算单元来区分不同型号，例如 RTX 4050 移动版与 RTX 4060 移动版可能使用相同或相近的核心 die。nv-uefi-unlocker 是一个用 Rust 编写的 UEFI 预驱动工具，通过 SEC2 scrubber、FWSEC/WPR2 和签名 Booter 等阶段，在操作系统驱动加载前执行任意 PLM 攻击载荷来解锁被屏蔽的核心。该工具声称已在大多数 RTX 20、30、40 系列及 GTX 16 系列显卡上验证。

**「实际影响」** 对于拥有 RTX 4050 移动版显卡的用户，该工具可在不更换硬件的情况下获得接近 RTX 4060 的核心数量和约 13% 的跑分提升，但设备仍报告为 RTX 4050 Laptop GPU，显存规格保持 6144 MB / 96-bit 不变。由于解锁仅在本次启动期间有效，用户每次开机都需重新运行该工具，且需调整安全启动设置，因此仅适合愿意折腾的硬核玩家。

<details><summary>参考链接</summary>
<ul>
<li>nv-uefi-unlocker/README.en.md at main · physicsdolphin/nv-uefi-unlocker · GitHub</li>
<li>GitHub - physicsdolphin/nv-uefi-unlocker: UEFI pre-driver NVIDIA GPU unlocker ( SS+rebar+GPC/TPC etc.) for Windows Linux Hackintosh and all EFI-bootable system (Rust): SEC2 scrubber -&gt; FWSEC/WPR2 -&gt; signed Booter -&gt; general-purpose arbitrary-PLM-attack falcgen-payload. Verified on most RTX 20 30 40 &amp; GTX 16 Series. · GitHub</li>
<li><a href="https://innovative-production.jp/en/news/nv-uefi-unlocker-rtx40-cuda-cores-4080-super-4050-guide">nv-uefi-unlocker Re-Enables RTX 40 CUDA Cores Without Flashing</a></li>
<li><a href="https://arabhardware.net/en/news/rtx-40-disabled-cores-unlock">Some RTX 40 GPUs regain disabled CUDA cores | ArabHardware</a></li>

</ul>
</details>

**标签**: `#GPU hardware`, `#open source`, `#firmware exploitation`, `#NVIDIA RTX 40`, `#hardware modding`

---

<a id="item-tech-news-5"></a>
### [LLM 工作原理：直观且可视化的入门指南](https://www.jonathanlhuang.com/llms/) ⭐️ 7.0/10

这篇可视化教程以直观方式介绍大型语言模型（LLM）的工作原理，面向希望获得可访问技术背景的读者。社区讨论认为其讲解清晰，但内容较为基础，可能未覆盖推理模型等新能力，因此适合入门而非深入研究。

hackernews · jonathanhuang · 12月30日 16:38 · [社区讨论](https://news.ycombinator.com/item?id=51120884)

**「背景」** LLM 通过在海量文本上训练，学习根据上下文预测下一个词元（token），从而生成连贯文本。理解这一基础机制是阅读各类 LLM 应用、推理模型和工具调用讨论的前提。

**「社区讨论」** 有评论指出，教程中“在提示词末尾重复指令可提高准确性”的说法在推理模型时代可能不再成立，因为推理 token 可起到类似的全局作用；另有评论认为该解释较为有限，推荐参考 Wolfram 的《What Is ChatGPT Doing… and Why Does It Work?》以及其他 CC-BY 许可的学习资源。

**标签**: `#large language models`, `#artificial intelligence`, `#machine learning`, `#technical explainer`, `#open source education`

---

<a id="item-tech-news-6"></a>
### [Shrooms.md：为 AI 代理注入迷幻风格提示](https://github.com/xraymemory/shrooms.md) ⭐️ 7.0/10

GitHub 项目 shrooms.md 通过向 AI 代理提供一份“迷幻风格”提示文件，探索代理在 psychedelic-style prompt engineering 下的涌现行为与艺术化输出。该项目在 Hacker News 上获得 433 分和 136 条评论，社区分享了代理生成交互式 HTML/JS 艺术、 surreal 叙事以及抽象联想等实验性结果。需要注意的是，这属于探索性实验而非经过独立验证的技术突破。

hackernews · idempotent\_ · 12月30日 16:34 · [社区讨论](https://news.ycombinator.com/item?id=51120843)

**「背景概念」** Prompt engineering 是通过调整输入提示来引导大语言模型输出的技术，而“agent personality engineering”则进一步尝试塑造代理的整体行为风格。shrooms.md 的做法是将一份具有迷幻意象的指令文件交给代理，观察其在约束之外产生的涌现行为，这与传统的 temperature 参数调高以增加输出方差的方法形成对照。

**「对实践者的意义」** 对于 AI/ML 从业者，该项目提供了一种非正式的实验路径：通过给代理附加风格化指令文件来观察涌现行为，可用于探索代理人格塑造和创意输出的边界。但社区讨论也提示，这种方法的效果可能与直接调高 temperature 参数存在重叠，且缺乏系统性对比，因此更适合作为灵感来源而非生产级方案。

**「社区讨论要点」** 用户 kinduff 报告其代理在读取 shrooms 文件后，自主构建了一个 HTML/JS 交互式 Serinette 音乐盒，过程中从打印机设置漂移到纸带和法国旧织机，最终停留在 Serinette 主题上。另一位用户 esikich 分享了 GPT 在数学示例之间生成 surreal 叙事的案例，例如邀请数学示例中的人物参加派对却被一个带录音机的小女孩赶走。isoprophlex 则质疑文件中“don't act high”的指令是否自相矛盾或适得其反，而 RickS 认为该概念虽有趣但更像噱头，并希望看到与 temperature 参数调高的对比。

**标签**: `#AI agents`, `#prompt engineering`, `#emergent behavior`, `#creative AI`, `#open source`

---

<a id="item-tech-news-7"></a>
### [CCC 演讲：终端模拟器如何通过转义序列泄露指纹](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 CCC 40c3 大会上，ryan-c 发表了题为《Fingerprinting the Terminally Online: Lies, Damned Lies, and Term=Xterm-256color》的演讲，探讨终端模拟器如何通过响应精心构造的转义序列泄露可识别信息。演讲涵盖终端指纹识别的多种技术手段，包括 Unicode 宽度测量、CPR（Cursor Position Report）延迟和字体检测等。社区讨论中，jquast 分享了他多年来的相关研究成果，包括基于 Unicode 宽度测量识别终端以及利用 CPR 自动响应延迟区分终端模拟器软件的方法。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景知识」** 终端模拟器在与主机通信时，会通过 ANSI 转义序列响应各种查询请求，例如报告光标位置、终端能力或字体信息。这些响应的差异可以被用来区分不同的终端模拟器软件，从而形成一种

**「社区讨论」** jquast 在评论中分享了他多年来在终端指纹识别方面的研究，包括通过 Unicode 宽度测量识别不自我标识的终端（项目 ttyscan），以及利用 CPR 自动响应延迟作为终端模拟器软件的独特指标。icecheese 提到一个实际应用场景：ASCII 艺术编辑器 Durdraw 可以利用字体检测来更准确地导出 Unicode 艺术为 PNG 或 GIF。Bender 询问指纹识别代码是否会开源，表示他在自己的 ssh 聊天服务器中已实现了最小化的指纹功能。piekvorst 则提出了一种反指纹思路——不使用传统终端模拟器，而是通过 9term 和 Acme 以纯文本方式连接 shell。nuc1e0n 批评自动检测 256 色或 24 位 ANSI 转义序列的做法不可靠且侵犯隐私，主张应让用户自行选择显示方式。

**标签**: `#terminal-emulators`, `#security`, `#fingerprinting`, `#escape-sequences`, `#privacy`

---

<a id="item-tech-news-8"></a>
### [深入 USB-C 的复杂性：故障排查工具与兼容性挑战](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇文章深入探讨了 USB-C 接口隐藏的复杂性和实际故障排查工具，突出了持续存在的硬件互操作性问题。社区讨论揭示了 USB-C 虽然统一了物理接口，但将兼容性问题转移到了更深层，导致静默故障难以诊断。评论者推荐了 whatcable（macOS）和 usbeehive（Linux）等开源工具来识别 USB-C 线缆的实际能力。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 接口的设计目标是统一各种设备的连接方式，但实际部署中暴露出大量兼容性问题。许多廉价设备虽然使用 USB-C 充电口，却不支持 USB PD（功率协商）协议充电器，因为厂商从未用合规充电器进行测试。这种问题源于 USB-C 协议中两个关键电阻的配置不当，导致设备无法正确协商充电功率。

**「影响」** 对于需要管理多设备充电的用户而言，USB-C 的兼容性问题意味着仍需携带多种线缆作为后备方案。开源工具如 whatcable 和 usbeehive 为技术用户提供了诊断线缆能力的手段，但普通用户仍面临难以判断故障来源（线缆、端口还是设备）的困境。

**「社区讨论」** 社区评论呈现两极观点：一方认为 USB-C 将明显的物理不兼容转移到了静默故障层面，增加了排查难度；另一方则认为只要做好研究，仍能真正实现 USB-C 标准化，带来携带单一充电器和线缆的便利。有用户指出廉价设备普遍不支持 PD 协议充电器，建议携带 USB-A 转 USB-C 线缆作为后备方案。

**标签**: `#USB-C`, `#hardware`, `#computer systems`, `#open source`, `#engineering`

---

<a id="item-tech-news-9"></a>
### [密码学工程文化中的过度设计问题](https://www.metzdowd.com/pipermail/cryptography/2026-December/039869.html) ⭐️ 7.0/10

这篇文章分析了密码学工程文化中的一个常见问题：工程师倾向于过度设计解决方案，而忽视了实际可用性。文章将这一倾向与安全通过隐蔽性（security through obscurity）的争论进行了类比。社区讨论中，多位评论者从不同角度探讨了这一现象，包括密码学作为最后手段的固有属性、安全措施对用户体验的破坏，以及 DKIM 等实际案例中的过度防护问题。

hackernews · upofadown · 12月30日 21:55 · [社区讨论](https://news.ycombinator.com/item?id=51125003)

**「背景」** 安全通过隐蔽性（security through obscurity）是一种长期存在争议的安全理念，主张通过隐藏系统细节而非依赖公开算法来提供保护。密码学社区传统上强调算法公开、形式化验证和理论安全保证，这与实用工程中的可用性需求之间存在张力。DKIM（域名密钥识别邮件）作为邮件认证协议，其密钥强度参差不齐但实际攻击案例极少，成为讨论中一个具体的反面案例。

**「影响」** 这一讨论对实际安全工程实践有直接影响：当安全措施过度追求理论完备性而牺牲可用性时，用户往往绕过或拒绝使用这些措施。例如，评论者指出强制双因素认证、严格的密码策略和限制性密钥证明（attestation）等做法虽然理论上更安全，但实际中损害了用户体验，甚至导致用户转向更不安全的替代方案。

**「社区讨论」** 评论者 brians 指出，密码学本质上是一种最后手段——只有在没有更好方案时才使用，因此它倾向于选择一种'最后防线'式的设计态度。RadiozRadioz 批评安全从业者经常为了防范极小攻击向量而破坏用户体验，并以 passkeys 为例指出其被过度限制性证明要求所拖累。woodruffw 则引用 DKIM 案例说明，尽管许多 DKIM 密钥非常薄弱，但几乎没有证据表明有人因此发起攻击，因为这些密钥保护的内容并不值得攻击。

**标签**: `#cryptography`, `#security engineering`, `#usability`, `#software design`, `#open source`

---

<a id="item-tech-news-10"></a>
### [IBM 停止为咨询部门多数岗位提供美国签证担保](https://www.lawcommentary.com/articles/ibm-visa-green-card-sponsorship-december-31-deadline) ⭐️ 7.0/10

IBM 决定不再为其咨询部门 IBM Consulting 提交或续签 H-1B 签证申请，这是 IBM 规模最大的业务部门，员工超过 11.5 万人，其中大多数在印度工作。该决定将直接影响依赖 H-1B 签证在美国工作的移民技术工作者，尤其是咨询部门的员工。社区讨论还指出，IBM 可能转向使用 L-1 签证，因为 L-1 签证没有申请费用，且与雇主绑定更紧密、员工难以更换工作。

hackernews · duhast · 12月30日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=51121758)

**「背景」** H-1B 签证是美国为外国技术工作者提供的临时工作签证，通常由雇主担保并提交申请。理论上存在一条规则：如果公司大规模裁员，在冷却期内不得雇佣 H-1B 工人，以确保 H-1B 工人填补的是真实的人才缺口。但社区评论指出，企业常通过钻规则措辞的空子来规避这一限制，使规则的实际效果偏离其初衷。

**「影响」** 对于 IBM Consulting 的员工和求职者而言，这一政策变化意味着依赖 H-1B 签证进入或留在该部门的机会大幅减少。如果 IBM 确实转向 L-1 签证，员工将面临更严格的雇主绑定和更难更换工作的限制，增加了职业流动性风险。此外，这一决定可能促使其他大型科技公司重新审视其签证担保策略。

**「社区讨论」** 社区评论者指出，美国移民系统最大的问题在于不可预测性——许多影响移民工作者的小规模政策变动往往不引人注目，却可能导致学生失去实习机会、家庭被迫仓促离境。有评论者以邻居家庭为例，描述了因签证政策变动而被迫在一天内打包离境的情况，强调了移民工作者面临的脆弱性。

**标签**: `#immigration policy`, `#tech industry`, `#workforce`, `#H-1B visa`, `#IBM`

---

<a id="item-tech-news-11"></a>
### [Helen Toner 呼吁 Google 澄清 Gemini 模型权重是否被盗](https://simonwillison.net/2026/Dec/30/helen-toner/) ⭐️ 7.0/10

Helen Toner 批评 Google 关于一起潜在模型权重盗窃事件的公告含糊不清，要求 Google 立即澄清是否确实发生了权重被盗。她指出，如果 Google 的模型权重确实被盗，这将是首个已知案例，即一家领先 AI 公司的模型权重被窃取。

rss · Simon Willison · 12月30日 12:44

**「背景」** Google 于 2026 年 12 月 29 日发布公告称，12 月 24 日和 25 日期间，其一个独立云测试环境遭到网络入侵，该环境托管 Gemini 模型。Google 表示未发现模型篡改、内部人员参与或未经授权访问客户、用户或训练数据的迹象，但公告未明确说明模型权重是否被窃取。多家媒体报道称，入侵者复制了 Gemini 4 Hydrogen 和 Carbon 版本的代码。

**「影响」** 如果模型权重确实被盗，这将是 AI 行业首次出现领先公司模型权重被窃取的事件，可能对 AI 安全实践和模型知识产权保护产生重大影响。Toner 的批评凸显了企业在披露安全事件时透明度不足的问题，受影响的用户和开发者需要关注 Google 后续是否提供更明确的说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://9to5google.com/2026/12/29/google-intrusion-gemini-copied/">Google suffers ‘cyber intrusion’: Gemini Carbon code stolen</a></li>
<li><a href="https://steamdb.com/en/ai/google-gemini-4-code-stolen">Hacker copied code of Gemini 4 Hydrogen and Carbon, Google says...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#model weights`, `#Google Gemini`, `#AI ethics`, `#AI industry`

---

<a id="item-tech-news-12"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

Qwen 于 12 月 30 日发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑。官方称该模型经过 100 轮以上编辑仍保持像素级一致，可参考最多 10 张图片，并原生输出 RGBA 透明图像、支持数十种语言渲染。API 定价为输入每张 0.008 美元（1K 和 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Qwen 是阿里巴巴旗下的大模型品牌，此前已推出文本和多模态模型。Qwen-Image-3.5 是其图像生成与编辑方向的最新版本，延续了多轮编辑和参考图引导的图像编辑范式。

**「影响」** 对于需要批量图像编辑或透明背景输出的开发者，Qwen-Image-3.5 的多轮编辑一致性和 RGBA 原生输出是可直接评估的特性。按张计费的透明定价（输入 0.008 美元/张，输出 1K 0.012 美元/张、2K 0.024 美元/张）便于成本估算，但需注意这些均为官方公布数据，尚无独立基准测试验证。

**标签**: `#image generation`, `#AI models`, `#Qwen`, `#image editing`, `#API pricing`

---

<a id="item-tech-news-13"></a>
### [小米发布 Xiaomi-Robotics-2 具身模型](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其为国内首个“真实场景开箱即用”的具身模型。该模型在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率；在小米汽车工厂拆料箱工位，两台机器人连续 20 小时自主作业，折叠 3,294 个料箱。小米称模型仅需上一代全量数据五分之一规模的微调数据即可达到上一代表现，并计划开源模型、提供 API 服务。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 具身模型指面向真实物理环境、驱动机器人完成感知与操作任务的 AI 模型，通常需要针对具体场景进行微调训练。“开箱即用”意味着模型无需针对新场景重新训练即可直接部署，而“开放任务评测”则是以未预先指定的任务检验模型泛化能力的评测方式。

**「影响」** 若开源和 API 计划落地，开发者和机器人厂商可直接基于 Xiaomi-Robotics-2 开发应用，降低具身模型的接入门槛；工厂连续作业数据则为其工业部署提供了参考。不过，上述指标均来自小米自身声明，报道未提供独立验证、方法细节或完整基准，使用者应将其视为厂商宣称而非已独立测量的结果。

**标签**: `#具身智能`, `#机器人`, `#人工智能`, `#开源模型`, `#工业自动化`

---

<a id="item-tech-news-14"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，访问被切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

据《纽约时报》报道，知情人士称 SpaceX 工程师曾秘密使用 Anthropic 的 AI 模型训练 xAI 的 Grok 聊天机器人。Anthropic 高管得知后提出异议，SpaceX 随即关闭员工对 Anthropic 模型的访问，并叫停涉及数百名员工的 Grok 训练项目，特斯拉工程师的访问也在同期被切断。几天后特斯拉恢复访问，部分 SpaceX 工程师也获恢复，但参与 Grok 训练者被永久切断访问。

telegram · zaihuapd · 12月30日 15:59

**「背景」** Grok 是马斯克旗下 xAI 公司开发的聊天机器人，而 Anthropic 是其竞争对手之一。Anthropic 的模型通常通过 API 或企业协议向客户提供，使用条款一般限制模型输出用于训练竞争模型。此次事件涉及企业 AI 访问权限与模型使用合规问题。

**「影响」** 参与 Grok 训练的 SpaceX 工程师被永久切断对 Anthropic 模型的访问，这意味着相关团队后续无法继续使用 Anthropic 的模型能力，可能影响 Grok 项目的训练进度。企业客户需关注自身 AI 使用条款是否限制模型输出用于训练竞争模型，以避免类似访问被切断的风险。

**标签**: `#artificial intelligence`, `#machine learning`, `#technology industry`, `#AI governance`, `#open source and licensing`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示官员倾向继续加息，部分人支持更大幅度](https://www.cnbc.com/2026/12/30/fed-officials-see-more-rate-hikes-ahead-with-some-open-to-bigger-moves-minutes-show.html) ⭐️ 9.0/10

美联储 12 月会议纪要显示，多数官员认为在通胀持续高企和经济强劲增长背景下，联邦基金利率目标区间仍需进一步上调；部分官员曾主张本次会议加息 50 个基点，但最终一致同意加息 25 个基点，将利率升至 4%-4.25%。

rss · CNBC Finance · 12月30日 19:43

**「背景」** 美联储官员将中性利率估计上调至 3.4%，较 9 月预测高 0.2 个百分点；中性利率指既不抑制也不刺激经济增长的利率水平。

**「影响」** 官员预计 2027 年至少再加息两次，若通胀未明显回落，更大幅度加息可能成为选项，这可能推高企业和家庭的借贷成本。

**标签**: `#Federal Reserve`, `#Interest Rates`, `#Inflation`, `#Monetary Policy`, `#Economic Outlook`

---

<a id="item-finance-news-2"></a>
### [斯里兰卡将成为首个开通空中出租车观光业务的国家](https://www.cnbc.com/2026/12/31/sri-lanka-tourism-air-taxis-ehang-china.html) ⭐️ 8.0/10

斯里兰卡已向中国的亿航智能颁发该国首张境外航空运营许可证，计划于 6 月底前在锡吉里耶旅游区投入约六架无人驾驶空中出租车开展观光业务。

rss · CNBC Finance · 12月30日 23:13

**「背景」** 亿航智能去年在中国取得适航证，原计划于 2025 年 6 月底前开始载客运营，但至今尚未启动；受中国监管态度趋于谨慎影响，公司已于 8 月撤回 2026 年收入指引，其美国上市股价年内已下跌约 80%。

**「影响」** 若运营顺利，空中出租车将扩展至斯里兰卡另外两个旅游区，并有望在 2028 年国家预算中获得政府支持；亿航首席财务官预计泰国将继斯里兰卡之后开放空中出租车的商业运营。

**标签**: `#eVTOL`, `#aviation regulation`, `#Sri Lanka tourism`, `#Ehang`, `#commercial technology deployment`

---

<a id="item-finance-news-3"></a>
### [市场监管总局发布外卖补贴规范十条](https://content-static.cctvnews.cctv.com/snow-book/index.html?item_id=7818677859660477132&amp;amp;channelId=1215) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，禁止平台强制或变相强制商家参加补贴活动、要求商家或骑手承担补贴成本，并要求补贴活动至少提前 7 日公开补贴金额、类型和起止时间等交易规则。

telegram · zaihuapd · 12月30日 12:53

**「背景」** 市场监管总局认为，平台“拼补贴、拼价格、控流量”会损害经营者、骑手和消费者利益，并加剧非理性竞争。

**标签**: `#市场监管`, `#外卖平台`, `#平台经济`, `#反垄断`, `#消费者权益`

---

<a id="item-finance-news-4"></a>
### [预测市场交易员对 2027 年利率前景看法分歧](https://www.cnbc.com/2026/12/30/prediction-market-traders-are-split-on-rate-outlook-for-2027.html) ⭐️ 7.0/10

预测市场交易员对美联储 2027 年加息次数看法不一：Kalshi 平台显示，加息两次的概率略低于三分之一，加息一次和三次的概率分别为 26%和 21%。

rss · CNBC Finance · 12月30日 19:47

**「背景」** 美联储今年 9 月和 12 月会议已将联邦基金利率目标区间累计上调 50 个基点至 4%至 4.25%，而 11 月个人消费支出价格指数同比上涨 3.8%，仍远高于美联储 2%的通胀目标。

**标签**: `#Federal Reserve`, `#interest rates`, `#prediction markets`, `#inflation`, `#monetary policy`

---

<a id="item-finance-news-5"></a>
### [淘宝闪购、美团因商户权限违规各被罚 200 万元](https://www.jfdaily.com/sgh/detail?id=4121688) ⭐️ 7.0/10

上海市市场监督管理局对淘宝闪购罚款 200 万元，因其未经商户协商即取得“爆品团”业务中商品新建、删除、结算价修改和名称修改等核心经营权限；北京市市场监督管理局对美团罚款 200 万元，因其未核查处置商家被强制参加“拼好饭”活动的投诉举报，且未经授权开通该业务的情况持续存在。

telegram · zaihuapd · 12月30日 09:01

**「背景」** “爆品团”和“拼好饭”均为平台促销活动，商户通常应自主决定是否参加及如何管理参与商品。

**标签**: `#platform regulation`, `#food delivery`, `#consumer protection`, `#merchant rights`, `#China`

---

<a id="item-finance-news-6"></a>
### [工信部、市场监管总局赴比亚迪、赛力斯等企业督导优化账期管理](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工信部会同市场监管总局近期组织第三方机构专家赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业现场督导调研，督促企业落实《保障中小企业款项支付条例》，及时支付供应商账款。下一步两部门将建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”思路常态化开展汽车及动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 《保障中小企业款项支付条例》是国务院制定的行政法规，旨在规范机关、事业单位和大型企业对中小企业账款的支付行为，防止拖欠中小企业账款。

**标签**: `#Chinese industrial policy`, `#automotive supply chain`, `#regulatory supervision`, `#corporate payment terms`, `#battery manufacturing`

---

<a id="item-finance-news-7"></a>
### [三星据报向苹果提出移动 DRAM 涨价 30%，一季度合约价或涨至多 21%](https://en.sedaily.com/article/20132686) ⭐️ 7.0/10

据《首尔经济日报》报道，三星向苹果提出移动 DRAM 涨价约 30%，苹果据悉已接受；2027 年第一季度移动 DRAM 合约价环比最高涨 21%，其中 LPDDR4X 4GB 涨 21%、LPDDR5X 12GB 涨 13%。

telegram · zaihuapd · 12月31日 00:47

**「背景」** 同期通用 NAND 因供应过剩而下跌，UFS 3.1 256GB 跌 8%、eMMC 5.1 16GB 跌 16%、消费级 512GB SSD 跌 4%；内存与闪存价格走势分化。

**标签**: `#memory prices`, `#semiconductors`, `#supply chain`, `#technology industry`, `#consumer electronics`

---
{% endraw %}
