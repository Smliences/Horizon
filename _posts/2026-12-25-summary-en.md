---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

{% raw %}
> From 31 items, 16 important content pieces were selected

---

**Technology News**
1. [Backdoor in upstream anacron since Dec 2025](#item-tech-news-1) ⭐️ 9.0/10
2. [Arm Hackintosh runs macOS with custom Metal driver for AMD RDNA3 GPUs](#item-tech-news-2) ⭐️ 8.0/10
3. [Researchers demonstrate 0-click AirDrop exploit chain via TLS bug](#item-tech-news-3) ⭐️ 8.0/10
4. [Jensen Huang says Nvidia will now be a frontier AI model company](#item-tech-news-4) ⭐️ 8.0/10
5. [OpenAI launches sound generation for ChatGPT and Codex on paid plans](#item-tech-news-5) ⭐️ 8.0/10
6. [Tencent Hunyuan releases and open-sources Hy4.1 flash with improved office and computer-use capabilities](#item-tech-news-6) ⭐️ 8.0/10
7. [New U.S. export restrictions leave used Nvidia AI chips in backlog](#item-tech-news-7) ⭐️ 8.0/10
8. [Dutch court orders Meta to halt smart-glasses sales in the Netherlands](#item-tech-news-8) ⭐️ 7.0/10
9. [Show HN: 5.3 km of the Berlin Wall rebuilt in 3D with 1984 graffiti](#item-tech-news-9) ⭐️ 7.0/10
10. [Janus-bead Brownian motion test detects four diseases in an hour](#item-tech-news-10) ⭐️ 7.0/10
11. [dbshare.town uses AT Protocol to share SQLite databases without centralized hosting](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenAI ends Intel Mac support for ChatGPT and Codex on January 15, 2027](#item-tech-news-12) ⭐️ 7.0/10
13. [Claude Code Projects adds inter-project messaging](#item-tech-news-13) ⭐️ 7.0/10
14. [TrendForce forecasts Samsung to overtake SK hynix in HBM revenue share by 2027](#item-tech-news-14) ⭐️ 7.0/10
15. [Microsoft plans native NVMe driver for Windows 11, with 34% faster reads in server tests](#item-tech-news-15) ⭐️ 7.0/10

**Financial News**
1. [Reuters: Dreame's expansion stalls as state funding dries up, leading to JD.com bailout](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Backdoor in upstream anacron since Dec 2025](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 9.0/10

A backdoor was introduced into upstream anacron in December 2025 and shipped in package versions 2.3-46 through 2.3-53, which reached Debian testing and sid, Ubuntu 26.10, and Kali Linux. The payload reads a file from /tmp and enables local privilege escalation to root. Debian stable releases are unaffected because they ship anacron 2.3-43 or earlier.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Context」** Anacron is a cron variant that handles jobs missed during suspend-to-RAM, primarily on desktop and laptop systems. The backdoor was discovered during an audit of Debian packages and affects versions 2.3-46 through 2.3-53, which are newer than any Debian stable release. The affected versions were shipped in Debian testing and sid, Ubuntu 26.10, and Kali Linux.

**「Who is affected」** Users on Debian stable are unaffected, but those on Debian testing or sid, Ubuntu 26.10, and Kali Linux should check their anacron version and update immediately. Ubuntu 26.10 desktop installs anacron by default, as do Debian testing live images. Administrators can search for the payload file in /tmp using the grep command shared in the discussion, though the file may have been deleted after execution.

**「Community analysis」** Commenters questioned why the backdoor was limited to local privilege escalation when the attacker had already social-engineered a large upstream change, and why the modification to an old, stable package was merged without scrutiny. One commenter noted that the payload file in /tmp grows to roughly 4300 bytes after anacron adds mail headers, so a simple 4096-byte file search would miss it, and provided a grep command targeting the Message-ID header to detect the real payload.

<details><summary>References</summary>
<ul>
<li>Backdoor found in anacron code that reached Debian testing, Ubuntu 26.10 and Kali | Global Eye 24</li>
<li>oss-security - backdoor in upstream anacron since Dec 2025</li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#open source`, `#Linux packages`, `#system administration`, `#vulnerability analysis`

---

<a id="item-tech-news-2"></a>
### [Arm Hackintosh runs macOS with custom Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling reports building an Arm-based Hackintosh called Thelio Astra that runs macOS with a custom Metal driver enabling AMD RDNA3 GPU support. The project addresses a major post-Intel compatibility gap by reverse-engineering Metal driver support for AMD GPUs on non-Apple Arm hardware. The Hacker News post drew 431 points and 207 comments, reflecting substantial community interest in the technical achievement.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Context」** Apple's transition from Intel to its own Arm-based M-series chips ended official support for running macOS on third-party x86 hardware, which had been the foundation of the Hackintosh community. The Metal graphics API has no public specification for GPU driver authors, making it difficult to write drivers for non-Apple GPUs. AMD's RDNA3 architecture is used in consumer discrete GPUs but has lacked macOS driver support outside of Apple's own silicon.

**「What it means」** For Hackintosh enthusiasts and developers who rely on AMD GPUs, this demonstrates that macOS-on-Arm is feasible on third-party hardware with sufficient driver reverse-engineering effort. The project may encourage further work on Metal driver compatibility for non-Apple GPUs, though the complexity of Metal without public specs means replication and maintenance will remain challenging.

**「Community reaction」** Commenter steelbrain offered to help validate the driver by suggesting it be run against their metal2vulkan conformance suite, noting that Metal lacks public specs for driver authors. Several commenters expressed surprise that Hackintosh efforts continued post-M1, with orthogonal\_cube noting they had assumed the art was over after Apple's Arm transition, while georgeburdell argued the opposite direction—running macOS on non-Apple hardware—is contrary to what most people want since Apple's hardware is best-in-class.

**Tags**: `#Hackintosh`, `#Arm`, `#AMD RDNA3`, `#Metal driver`, `#macOS`

---

<a id="item-tech-news-3"></a>
### [Researchers demonstrate 0-click AirDrop exploit chain via TLS bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

Security researchers have published a demonstration of a full 0-click AirDrop exploit chain that combines a TLS vulnerability with a separate PDF vulnerability and reportedly includes a sandbox escape. The chain allows an attacker to compromise an iOS device without any user interaction, raising questions about the effectiveness of Apple's Lockdown Mode, which the researchers say does not fully mitigate the forged identity issue at the core of the attack.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「Why it matters」** AirDrop is Apple's proximity-based file-sharing protocol for iOS and macOS devices. A 0-click exploit chain means an attacker can compromise a device without the victim taking any action, making it particularly dangerous. The disclosure also highlights ongoing concerns about iOS sandboxing, as community commenters questioned why the PDF viewer and its libraries are not more tightly sandboxed, noting that PDF exploits are a recurring problem on the platform.

**「What users should know」** iOS users who rely on AirDrop should be aware that a 0-click chain exploiting a TLS bug and a PDF vulnerability can compromise a device without interaction. Lockdown Mode provides partial mitigation by requiring user approval before accepting files, but the researchers note that the forged identity attack vector still works even with Lockdown Mode enabled. The researchers also indicated they are holding three additional critical iOS exploits, including a sandbox escape, though it is unclear whether these have been disclosed to Apple.

**「Community reaction」** Community commenters expressed concern about the combination of the AirDrop and PDF exploits, with one noting the pairing is 'absolutely fatal.' Others questioned why iOS remains particularly susceptible to PDF viewer exploits despite expectations that the viewer and its libraries would be sandboxed. A commenter also raised the question of whether the three additional critical exploits, including a sandbox escape, have been disclosed to Apple or are being withheld.

**Tags**: `#security research`, `#iOS exploitation`, `#AirDrop vulnerability`, `#TLS bug`, `#sandbox escape`

---

<a id="item-tech-news-4"></a>
### [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 8.0/10

Jensen Huang reportedly said Nvidia will become a frontier AI model company, marking a shift from selling chips to retaining ownership of its technology through the supply chain and offering hardware as a service where end-use questions exist. The reported move could put Nvidia in direct competition with cloud providers and AI labs that buy its hardware, while raising questions about the talent needed to train frontier models. The supplied excerpt does not independently verify the announcement or its technical details, so this remains a reported strategic claim rather than confirmed execution.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia has historically been a supplier of GPUs and AI infrastructure to cloud providers, AI labs, robotics companies, and other customers. Huang's reported comments describe a model in which Nvidia would retain ownership of its technology through the entire supply chain and rent chips rather than sell them where end-use questions exist, turning hardware access into a subscription-style arrangement.

**「Impact」** If implemented, the shift could create conflicts between Nvidia and customers that currently buy its chips, particularly AI labs and cloud providers that may also be developing their own GPUs or ASICs. Robotics deployments could face a different infrastructure tradeoff: remote inference may work for many ML workloads, but factories running large numbers of robots may prefer local inference hardware for latency, safety, and continuity reasons.

**「Community discussion」** Commenters were divided: some welcomed potential competition for OpenAI and Anthropic, while others warned that competing with Nvidia's own customers could repeat the fate of 3dfx, which was acquired by Nvidia. Others argued the biggest obstacle is talent, noting that frontier-model expertise is concentrated in a small pool of people already hired by leading AI labs.

**Tags**: `#artificial intelligence`, `#Nvidia`, `#machine learning infrastructure`, `#robotics`, `#technology industry`

---

<a id="item-tech-news-5"></a>
### [OpenAI launches sound generation for ChatGPT and Codex on paid plans](https://deploymentsafety.openai.com/sound) ⭐️ 8.0/10

OpenAI has launched sound generation for ChatGPT and Codex, available globally on web and desktop for eligible users on paid plans starting with Go and above. The feature generates sound effects, ambience, instrumental music, and speech from text descriptions, driven by a newly trained model that does not support editing existing recordings. Safety measures include input screening before generation and post-generation review, with Google DeepMind's SynthID watermark embedded in generated audio; OpenAI reports minimum combined interception rates of 96.3% for self-harm content and 96.6% for sexual content.

telegram · zaihuapd · Dec 24, 04:16

**「Context」** OpenAI's Sound System Card describes a two-stage safety pipeline: input screening checks the user request, including transcript and any directions for voices or sound effects, to block violative requests before generation occurs. The feature is enabled by default for eligible users and, in ChatGPT, requires Work mode with higher reasoning enabled. Separately, OpenAI has announced textGrain, a watermarking approach for text generated by ChatGPT that operates through word-choice patterns, distinct from the SynthID audio watermarking applied to this sound generation feature.

**「Who is affected」** Paid ChatGPT and Codex users on Go and above plans can access sound generation immediately on web and desktop, with the feature enabled by default. Users should note that the model generates new audio from text descriptions only and cannot edit or modify existing recordings. The SynthID watermark provides a provenance signal for generated audio, though detection capabilities and limitations are governed by Google DeepMind's SynthID system rather than OpenAI alone.

<details><summary>References</summary>
<ul>
<li><a href="https://deploymentsafety.openai.com/sound/sound.pdf">Sound System Card</a></li>
<li><a href="https://help.openai.com/en/articles/20001764-generating-sound-in-chatgpt-and-codex">Generating sound in ChatGPT and Codex | OpenAI Help Center</a></li>
<li><a href="https://slopornot.ai/blog/chatgpt-watermark-textgrain">ChatGPT Watermark : What OpenAI &#x27;s textGrain Means for Text</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#audio generation`, `#AI safety`, `#ChatGPT`, `#developer tools`

---

<a id="item-tech-news-6"></a>
### [Tencent Hunyuan releases and open-sources Hy4.1 flash with improved office and computer-use capabilities](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 8.0/10

Tencent's Hy team released and open-sourced Hy4.1 flash on December 24, 2026, targeting office work, frontend development, and computer operation. The model uses a Mixture-of-Experts architecture with 220 billion total parameters and 12 billion activated per token, supports image-and-text input and a 1 million-token context window. Tencent reports 74.9% task success on OSWorld 2.1, up 6.8 percentage points from Hy4 flash, while keeping pricing unchanged from Hy4 flash. The flagship Hy4 was also updated to reduce overthinking and token usage at the same price.

telegram · zaihuapd · Dec 24, 07:34

**「Why it matters」** Hy4.1 flash is an incremental release in Tencent Hunyuan's Hy model family, building on the earlier Hy4 flash. Its Mixture-of-Experts design activates only a small fraction of its 220 billion parameters per token, allowing large model capacity with lower inference cost. OSWorld is a benchmark for evaluating computer-use agents, making the reported success-rate gain directly relevant to office automation and agent workflows.

**「Practical impact」** Developers and organizations can use the open-sourced Hy4.1 flash for image-and-text tasks requiring long context, such as document processing and computer-operation agents, without a price increase over Hy4 flash. Teams should verify the reported OSWorld 2.1 result independently before relying on it for production agent evaluation, since the figure is a vendor-reported benchmark.

**Tags**: `#腾讯混元`, `#开源大模型`, `#MoE架构`, `#AI智能体`, `#办公自动化`

---

<a id="item-tech-news-7"></a>
### [New U.S. export restrictions leave used Nvidia AI chips in backlog](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 8.0/10

New U.S. restrictions on AI-chip exports to China, enacted after Congress passed a fresh control bill this week, have created a backlog of used Nvidia GPUs, with some resellers unable to legally export chips they hold. GPU Mart founder Jack Duhamel described the market as hit by a "supply shock." The disruption also carries financial exposure, as institutional investors and pension funds hold billions of dollars in debt collateralized by these GPUs, though analysts reportedly believe the impact will not spill over, given the secondary market's estimated annual transaction volume of only about $1 billion.

telegram · zaihuapd · Dec 25, 02:17

**「Context」** The U.S. House advanced a package of advanced AI chip export control bills on December 21, 2026, sending the legislation to President Donald Trump's desk, with the most advanced AI chip exports to China and other countries of concern banned under the new law and less powerful chip sales subject to Commerce Department approval. Nvidia had already faced intense scrutiny in recent weeks over how Chinese companies access its chips, both through remote access and alleged smuggling into the country.

**「Impact」** Resellers holding used Nvidia GPUs face a compliance constraint on exports, and the backlog pressures the collateral value underpinning billions of dollars in GPU-backed debt held by institutional investors and pension funds. This compounds a financing risk already flagged earlier in 2026, when Nvidia CEO Jensen Huang pitched GPUs as long-term collateral to unlock $500 billion in funding amid questions over how fast the chips depreciate, and analysts warned that customer defaults, falling GPU resale values, and weaker AI demand could leave lenders struggling to recover their money.

<details><summary>References</summary>
<ul>
<li><a href="https://www.npr.org/2026/12/21/nx-s1-6087207/congress-nvidia-china-export-control-bill">Congress just made it harder to sell Nvidia chips to China ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/03/nvidia-china-chip-access-rules.html">Nvidia China chip access rules reshape AI market - CNBC</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/house-ai-chip-export-control-nvidia.html">House passes AI export control bills amid Nvidia scandal fallout</a></li>
<li><a href="https://www.benzinga.com/Opinion/26/10/62410350/nvidia-gpu-become-wall-street-collateral-as-ai-financing-expands">Nvidia GPUs Become Wall Street Collateral As AI Financing ...</a></li>
<li><a href="https://www.cnbc.com/2026/08/11/nvidia-ai-funding-jensen-huang-china-risk.html">Nvidia $500B AI funding: Jensen Huang’s plan faces China risk</a></li>
<li><a href="https://www.forbes.com/sites/jimosman/2026/08/16/nvidia-ai-financing-is-the-500-billion-risk-investors-arent-watching/">Nvidia AI Financing Is The $500 Billion Risk Investors Aren’t ...</a></li>

</ul>
</details>

**Tags**: `#AI chips`, `#export controls`, `#Nvidia`, `#technology industry`, `#secondary markets`

---

<a id="item-tech-news-8"></a>
### [Dutch court orders Meta to halt smart-glasses sales in the Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to halt sales of its smart glasses in the Netherlands, according to a Reuters report. The ruling raises questions about privacy, covert recording, and the regulation of camera-equipped consumer devices. The source material does not specify the court, the legal basis, the scope of the order, or whether it takes immediate effect.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Why it matters」** Camera-equipped smart glasses can record video and audio in public spaces, creating concerns about bystanders being filmed without clear notice. Commenters cited Dutch criminal provisions on secretly filming strangers in public and recording audio, as well as civil liability for posting such material without consent.

**「Potential effect」** If enforced, the order could remove Meta's smart glasses from the Dutch market and affect consumers, retailers, and anyone relying on the devices for recording. The available source does not establish whether existing owners must stop using the glasses or whether the ruling applies only to sales.

**「Community debate」** Commenters disagreed over whether the ruling treats smart glasses differently from storefront CCTV, smartphones, or other small cameras. One commenter argued that secretly filming strangers in public or recording audio is already criminal under Dutch law, while another said the case also involved Luxottica and the Ray-Ban brand associated with Meta's glasses.

**Tags**: `#smart glasses`, `#privacy`, `#surveillance`, `#consumer technology`, `#regulation`

---

<a id="item-tech-news-9"></a>
### [Show HN: 5.3 km of the Berlin Wall rebuilt in 3D with 1984 graffiti](https://mackgrenfell.com/berlin-wall) ⭐️ 7.0/10

A Show HN post by mackgrenfell presents an AI-assisted 3D reconstruction of 5.3 km of the Berlin Wall, including period graffiti from 1984. The project is presented as a digital preservation effort, and the community discussion centers on its technical execution and historical fidelity rather than on a product release or measured performance claim.

hackernews · mektrik · Dec 24, 11:07 · [Discussion](https://news.ycombinator.com/item?id=51035998)

**「Why this matters」** The Berlin Wall was largely dismantled after German reunification, with fragments sold as souvenirs, making large-scale physical preservation impractical. Digital reconstruction offers a way to preserve the wall's appearance at a specific historical moment, though the project's fidelity to original photographs is debated in the comments.

**「What users should know」** The reconstruction is publicly accessible at mackgrenfell.com/berlin-wall, but commenters report that the AI-generated graffiti is simplified compared with original photographs and that some reference images contain more graffiti than the model shows. Users seeking high-fidelity historical documentation should treat the model as an interpretive reconstruction rather than a photographic archive.

**「Community reaction」** Commenters praised the project's ambition and asked about its token usage and how to build similar reconstructions for other heritage sites, while others argued the graffiti reconstructions lack the character of the original photographs and suggested projecting source images onto the wall where possible. These are community opinions about fidelity, not independent measurements of the model's accuracy.

**Tags**: `#3D modeling`, `#digital preservation`, `#AI-assisted creation`, `#historical reconstruction`, `#community project`

---

<a id="item-tech-news-10"></a>
### [Janus-bead Brownian motion test detects four diseases in an hour](https://conductorshare.nd.edu/news/new-technology-can-diagnose-four-deadly-diseases-in-an-hour/) ⭐️ 7.0/10

A blood-analysis technique uses micron-scale Janus beads and Brownian motion to identify disease biomarkers, with community discussion highlighting both its promise and open validation questions. The method detects disease-related exosomes by measuring how bead binding slows their rotation, and the discussion links to the underlying study while raising questions about scalability, accuracy, and comparison with existing methods. The item describes a substantive research development rather than a widely adopted diagnostic product.

hackernews · giuliomagnifico · Dec 24, 10:20 · [Discussion](https://news.ycombinator.com/item?id=51035653)

**「Background」** Janus beads are micron-scale fluorescent particles coated with metal on one side, making them visible only when the metal faces away from the detector. When such beads bind to exosomes—small lipid bubbles involved in cell signaling—their rotation slows, providing a measurable signal for disease-related biomarkers.

**「Community discussion」** Commenters linked to the underlying study and described the bead-binding mechanism, while questioning whether the technique can scale beyond the initial four-disease checks and how accurately it compares with existing methods. One commenter compared the vision to Theranos, and another argued that drawing more blood for more accurate, broader results would be preferable to a less complete test.

**Tags**: `#biotechnology`, `#medical diagnostics`, `#nanotechnology`, `#machine learning applications`, `#research`

---

<a id="item-tech-news-11"></a>
### [dbshare.town uses AT Protocol to share SQLite databases without centralized hosting](https://simonwillison.net/2026/Dec/24/dbshare-town/) ⭐️ 7.0/10

Alex Garcia's dbshare.town project enables publishing SQLite databases using the AT Protocol, the decentralized protocol that powers Bluesky. In the Datasette Advent Day 24 video, Garcia demonstrates how the service works, its integration with Datasette Lite, and how the AT Protocol architecture means he does not need to host any of the shared files himself despite operating the dbshare.town service. The project represents a novel approach to decentralized database sharing that leverages existing AT Protocol infrastructure rather than requiring centralized file hosting.

rss · Simon Willison · Dec 24, 22:58

**「Background」** The AT Protocol is a decentralized social networking protocol developed as the foundation for Bluesky, designed to allow portable data and identity across federated services. Datasette Lite is a browser-based version of the Datasette tool that enables exploring and publishing SQLite databases directly in a web browser without server-side processing.

**「Impact」** For developers who want to share SQLite databases without managing file hosting infrastructure, dbshare.town offers a model where the AT Protocol handles data distribution, reducing the operational burden on the service operator. The integration with Datasette Lite means users can publish and explore databases through a familiar interface while benefiting from decentralized storage.

**Tags**: `#sqlite`, `#datasette`, `#at-protocol`, `#open-source`, `#decentralized-web`

---

<a id="item-tech-news-12"></a>
### [OpenAI ends Intel Mac support for ChatGPT and Codex on January 15, 2027](https://9to5mac.com/2026/12/23/openai-is-dropping-intel-mac-support-for-chatgpt-and-codex-next-month/) ⭐️ 7.0/10

OpenAI will stop officially supporting Intel Mac versions of the ChatGPT desktop app, Codex CLI, and Codex IDE extension on January 15, 2027. Existing installations will remain usable, but future updates may not be compatible or receive fixes. Users on Apple Silicon Macs running Intel versions can switch to native builds.

telegram · zaihuapd · Dec 24, 07:00

**「Why it matters」** Apple has transitioned Mac hardware from Intel processors to its own Apple Silicon chips, and software vendors increasingly distinguish between native Apple Silicon builds and Intel-only versions. This change removes official compatibility guarantees for the Intel builds of OpenAI's coding and assistant tools.

**「Effect on users」** Developers and other users on Intel Macs can continue using their current ChatGPT and Codex installations after the deadline, but should not expect compatibility or fixes in future releases. Those on Apple Silicon Macs running Intel versions should migrate to native builds to retain official support.

**Tags**: `#OpenAI`, `#ChatGPT`, `#Codex`, `#Intel Mac`, `#software compatibility`

---

<a id="item-tech-news-13"></a>
### [Claude Code Projects adds inter-project messaging](https://x.com/ClaudeDevs/status/2135828462955081861) ⭐️ 7.0/10

Claude Code Projects now supports inter-project messaging, allowing users to ask Claude to send a message to another project and bring the result back into the current conversation. Each project maintains its own independent context, enabling delegated, context-isolated work. The feature is available to Pro, Max, and Ultra users.

telegram · zaihuapd · Dec 24, 09:31

**「Context」** Claude Code Projects is Anthropic's project-based workflow feature within Claude Code, where each project maintains its own context. The new inter-project messaging capability extends this by allowing users to delegate tasks across projects rather than working within a single context.

**「What it means for users」** Developers using Claude Code can now delegate subtasks to separate projects with isolated contexts and receive results back in their current conversation, supporting multi-agent orchestration workflows. Users on Pro, Max, and Ultra plans can access this feature immediately.

**Tags**: `#Claude Code`, `#AI agents`, `#developer tools`, `#multi-agent workflows`, `#Anthropic`

---

<a id="item-tech-news-14"></a>
### [TrendForce forecasts Samsung to overtake SK hynix in HBM revenue share by 2027](https://longbridge.com/en/news/309658257) ⭐️ 7.0/10

TrendForce forecasts Samsung's HBM revenue share will rise from 34% in 2026 to 40% in 2027, overtaking SK hynix, whose share is projected to fall from 45% to 32%; Micron is expected to increase from 21% to 23%. The forecast attributes Samsung's growth to stable HBM4 performance, new platform ramp-up, Google ASIC demand for HBM3e, and rising volumes and prices, while SK hynix faces HBM4 pricing gaps and contract price constraints tied to high NVIDIA shipment concentration. This is a forward-looking forecast rather than a confirmed market outcome.

telegram · zaihuapd · Dec 24, 12:17

**「Background」** HBM is high-bandwidth memory used in AI accelerators and other high-performance computing systems, where Samsung, SK hynix, and Micron are the three major suppliers. TrendForce's forecast is supported by external reporting: TrendForce's own press release states that differences in customer mix and contract pricing strategies are expected to reshape HBM market share by revenue in 2027, with Samsung poised to reclaim the top position through growth in both shipment volumes and selling prices. Separately, Counterpoint Research data reported by Korea Times and KB Securities also projects Samsung reaching 40% in 2027, though KB's figures are shipment-based shares rather than revenue shares.

**「Impact」** If the forecast holds, Samsung would regain the leading position in HBM revenue share, which could affect procurement and pricing negotiations for AI hardware buyers who currently rely heavily on SK hynix supply. The forecast also signals that HBM4 pricing dynamics and customer concentration—particularly SK hynix's exposure to NVIDIA shipments—may become more significant competitive factors than raw production capacity. Buyers and suppliers should treat these figures as projections, not confirmed market results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.trendforce.com/presscenter/news/20261224-13372.html">Samsung Poised to Reclaim HBM Revenue Leadership in 2027 as ...</a></li>
<li><a href="https://www.koreatimes.co.kr/business/companies/20261221/samsung-forecast-to-overtake-sk-hynix-in-global-hbm-market-in-2027">Samsung forecast to overtake SK hynix in global HBM market in ...</a></li>
<li><a href="https://en.sedaily.com/market/2026/12/22/samsung-to-top-hbm-market-in-2027-with-40-percent-share-kb">Samsung to Top HBM Market in 2027 With 40% Share, KB Says</a></li>

</ul>
</details>

**Tags**: `#HBM`, `#AI hardware`, `#semiconductor market`, `#memory industry`, `#supply chain`

---

<a id="item-tech-news-15"></a>
### [Microsoft plans native NVMe driver for Windows 11, with 34% faster reads in server tests](https://www.windowslatest.com/2026/12/24/windows-11-to-get-a-free-ssd-speed-boost-with-a-native-nvme-driver-that-made-reads-34-faster-in-microsofts-windows-server-tests/) ⭐️ 7.0/10

Microsoft plans to bring a native NVMe driver to consumer Windows 11, bypassing SCSI command translation for storage reads and writes. In a server test with four enterprise SSDs, 4 KB reads rose from about 10 million to 13.4 million per second, an increase of roughly 34%. Microsoft said in August that it aimed to reach preview within the year, and Windows Latest understands additional previews may support it in January 2027, or February if delayed.

telegram · zaihuapd · Dec 25, 01:28

**「Why native NVMe matters」** Windows has traditionally accessed NVMe storage through a SCSI-based translation layer, adding overhead that a native NVMe driver can remove. Microsoft introduced this architecture in Windows Server 2025, where its official announcement reported up to 80% higher IOPS in 4K random read workloads, though Windows 11 support has remained test-only.

**「What it means for users」** Windows 11 users with NVMe SSDs could see faster storage performance once the driver ships in a preview, but the reported 34% gain comes from a single four-SSD server test and should not be assumed to apply to consumer machines. Users should wait for an official Windows Insider build rather than relying on registry or driver-patcher tools to enable the feature.

<details><summary>References</summary>
<ul>
<li><a href="https://wccftech.com/microsoft-is-bringing-native-nvme-support-to-windows-11-promising-faster-ssd-performance-lower-cpu-overhead-and-better-slc-caching/">Microsoft Is Bringing Native NVMe Support to Windows 11 ...</a></li>
<li><a href="https://eztoolset.com/native-nvme-i-o-path-in-windows-server-2025-and-windows-11-what-the-performance-boost-really-means/">Native NVMe in Windows Server 2025: Performance, Support, and...</a></li>

</ul>
</details>

**Tags**: `#Windows 11`, `#NVMe storage`, `#operating systems`, `#performance optimization`, `#Microsoft`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Reuters: Dreame's expansion stalls as state funding dries up, leading to JD.com bailout](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 8.0/10

Reuters reports that Dreame Technology shelved its planned 2027 Hong Kong IPO after local state capital commitments tightened, triggering a liquidity crisis, roughly 10,000 job cuts, and the closure of its satellite, auto, and aviation businesses, before turning to JD.com for a bailout.

telegram · zaihuapd · Dec 24, 10:17

**「Background」** Dreame's expansion had relied heavily on local government funding, with 23 of 29 funds linked to its Sky Factory unit receiving local government participation and cumulative committed contributions of 14.2 billion yuan across more than 80 startups.

**Tags**: `#公司融资`, `#IPO`, `#地方国资`, `#企业扩张`, `#京东纾困`

---
{% endraw %}
