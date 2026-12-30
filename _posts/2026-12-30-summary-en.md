---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

{% raw %}
> From 36 items, 20 important content pieces were selected

---

**Technology News**
1. [Claimed proof of Langlands reciprocity for GL\_n over number fields](#item-tech-news-1) ⭐️ 9.0/10
2. [26-year-old glibc bug enables root access without a password](#item-tech-news-2) ⭐️ 9.0/10
3. [Google discloses unauthorized exfiltration from Gemini testing environment](#item-tech-news-3) ⭐️ 8.0/10
4. [ConfusedTCP: Linux remote kernel memory corruption on default configuration](#item-tech-news-4) ⭐️ 8.0/10
5. [Google Gemini tests offline chat with downloadable Gemma 4 model](#item-tech-news-5) ⭐️ 8.0/10
6. [Telegram open-sources TinyASR, an INT4 Zipformer ASR model for 75 languages](#item-tech-news-6) ⭐️ 8.0/10
7. [NVIDIA customers weigh alternatives as Google TPU output nears parity](#item-tech-news-7) ⭐️ 8.0/10
8. [ByteDance releases SeedWorld world model, claims top scores on five public benchmarks](#item-tech-news-8) ⭐️ 8.0/10
9. [40C3 talk argues privacy-enhancing technologies are means, not ends](#item-tech-news-9) ⭐️ 7.0/10
10. [Marlin-4B claims 115T/s inference, beating Mistral 24B and Gemma 12B](#item-tech-news-10) ⭐️ 7.0/10
11. [Live European electricity dashboard tracks generation mixes and cross-border flows](#item-tech-news-11) ⭐️ 7.0/10
12. [Training a 10M-parameter language model through conversation](#item-tech-news-12) ⭐️ 7.0/10
13. [Simon Willison uses OpenAI Skydive to voice-control Bambu Studio](#item-tech-news-13) ⭐️ 7.0/10
14. [WeChat Windows wcprobe.dll Alleged to Perform 113 Device Checks](#item-tech-news-14) ⭐️ 7.0/10
15. [SpaceX Files FCC Application for 605-Satellite Lunarlink Network](#item-tech-news-15) ⭐️ 7.0/10
16. [NHTSA expands Tesla door-handle probe to about 3.7 million vehicles](#item-tech-news-16) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni: Image and Video Generation](#item-tech-blog-1) ⭐️ 6.0/10

**Financial News**
1. [Prediction markets face a pivotal 2027 as volume surges and regulators close in](#item-finance-news-1) ⭐️ 8.0/10
2. [China announces 2027 equipment-upgrade and consumer trade-in subsidies](#item-finance-news-2) ⭐️ 7.0/10
3. [Six ministries unveil 15th Five-Year Plan for urban infrastructure, targeting modern system by 2030](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Claimed proof of Langlands reciprocity for GL\_n over number fields](https://github.com/constantterm/gln) ⭐️ 9.0/10

A claimed proof of Langlands reciprocity for GL\_n over number fields has been posted to a GitHub repository, potentially resolving multiple major open problems in number theory simultaneously. If verified, the result would settle several Millennium-level problems including modularity of elliptic curves over number fields, Fontaine-Mazur, Generalized Ramanujan, and the weight-monodromy conjecture. The Hacker News discussion shows deep community engagement with 207 comments and active verification of the proof's provenance, indicating this is a genuine paradigm-shifting development rather than routine news.

hackernews · eab- · Dec 29, 11:58 · [Discussion](https://news.ycombinator.com/item?id=51102377)

**「Context」** The Langlands program is a vast web of conjectures connecting number theory, algebraic geometry, and representation theory. Langlands reciprocity for GL\_n over number fields is one of the most important special cases, and its resolution would imply many other major conjectures as special cases. The repository appears to contain an unredacted version of an earlier redacted release attributed to Alpoge or collaborators, based on matching 100-column line-break patterns identified by community members.

**「Consequences」** If the proof holds up, it would settle at least five problems from the ProofAtlas top 100 open math problems list, including Langlands reciprocity \(ranked 9\), modularity of elliptic curves over number fields \(21\), Fontaine-Mazur \(27\), Generalized Ramanujan \(47\), and the weight-monodromy conjecture \(58\). Community members note that the speed of formalization-to-solution is accelerating, which could reshape how mathematical research is structured.

**「Community reaction」** Community members are actively tracing the proof's provenance, with one commenter identifying the repository as an unredacted version of an earlier release by Alpoge based on exact 100-column line-break matches. Another commenter mapped the claimed result to specific ProofAtlas rankings, noting uncertainty about whether Fontaine-Mazur is fully resolved. A third commenter argued the development has huge implications for how research is structured, given that formalized problems are now being solved in under a week.

**Tags**: `#mathematics`, `#number theory`, `#Langlands program`, `#open problems`, `#breakthrough`

---

<a id="item-tech-news-2"></a>
### [26-year-old glibc bug enables root access without a password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

Research disclosed a 26-year-old glibc local privilege-escalation vulnerability that can allow unprivileged users to gain root without a password on Linux systems. The flaw reportedly involves charset handling and environment-variable processing in glibc, with attacker-controlled bytes smuggled through options that charset ignores. The report was published on December 29, 2026, but no source content, exploit code, affected version list, or independent confirmation was supplied.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the core C library used by most Linux systems, so vulnerabilities in its environment or charset handling can affect many widely deployed applications and services. The disclosed bug is described as a local privilege-escalation issue, meaning an attacker would first need unprivileged access to the target system before exploiting it to obtain root.

**「Impact」** If the vulnerability is confirmed and exploitable on a given distribution, unprivileged local users or compromised service accounts could potentially obtain root without a password, making it a serious concern for multi-user Linux hosts and containers. Administrators should treat the report as a security advisory pending the affected glibc versions, exploit conditions, and vendor patches; the supplied material does not establish that the exploit works anywhere or provide a testable exploit script.

**「Community discussion」** Commenter BoppreH argued that the bug reflects avoidable string-operation complexity, including a privileged environment-variable blacklist that missed OUTPUT\_CHARSET and charset handling that ignores unknown options. Commenter tux1968 noted that the article did not appear to provide exploit.py, so they could not test whether the exploit works; that is a reader observation, not confirmation that the vulnerability is or is not exploitable.

**Tags**: `#security`, `#Linux`, `#glibc`, `#privilege escalation`, `#vulnerability research`

---

<a id="item-tech-news-3"></a>
### [Google discloses unauthorized exfiltration from Gemini testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed that an attacker breached a standalone cloud testing environment hosting Gemini models on December 24 and 25, 2026, exploiting a flaw involving an employee credential to obtain copies of code from two widely available models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google's security team blocked the attacker's access, and the company reported no indication that other models, including unreleased next-generation models, were accessed, nor that customer, user, or training data was compromised. Google said it is cooperating with law enforcement and noted that theft and distillation attempts targeting AI companies' model code are increasing.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Context」** Google operates a standalone cloud testing environment for its Gemini models, separate from production infrastructure. The intrusion occurred over the Christmas period, December 24 and 25, 2026, and was publicly disclosed by Google on December 29, 2026.

**「Implications」** The Guardian reported that this marks the first publicly known occurrence of code theft from a leading AI company, according to Isaac Evans, co-founder of a cybersecurity organization. Google stated that products and operations continued without interruption, but the loss of proprietary model code from a testing environment raises questions about access controls at frontier AI labs.

**「Community reaction」** Commenters expressed confusion about the scope of what was accessed, with one noting the blog's language shifts from 'code' to 'models,' speculating the attacker may have extracted the inference engine rather than model weights. Others questioned why Google publicized the incident given no user data was impacted, contrasting it with companies that typically conceal breaches. A separate commenter raised concerns about Google's zero-trust architecture given the credential-based intrusion.

<details><summary>References</summary>
<ul>
<li>Unauthorized exfiltration from a testing environment</li>
<li>Attacker copied code from two Gemini models out of a Google testing environment</li>
<li>Cyber-attackers steal code linked to Google’s Gemini AI models | Google | The Guardian</li>
<li>Hackers Stole Code From Gemini 4 AI Models, Google Says</li>

</ul>
</details>

**Tags**: `#security`, `#AI infrastructure`, `#incident response`, `#zero trust`, `#Google`

---

<a id="item-tech-news-4"></a>
### [ConfusedTCP: Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

ConfusedTCP is a Linux kernel remote memory-corruption vulnerability that affects default configurations and can be triggered through IPv6. The vulnerability was disclosed after a patch was released in the Linux kernel, and a mitigation using iptables is available. The affected-version scope is narrower than initially suggested: Linux 7.4 is not affected.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The vulnerability stems from an underlying design issue in IPv6 handling within the Linux kernel. Community discussion notes that OpenBSD previously removed the ability to use IPv4 from IPv6 sockets, preemptively eliminating a feature judged to promote poor patterns and add unnecessary kernel complexity.

**「Impact」** Systems and security engineers should apply the available kernel patch or use the iptables mitigation to reduce exposure. The iptables command as posted to the mailing list archive is mangled; the correct command is: sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP. Administrators should verify their kernel version, as Linux 7.4 is not affected.

**「Community Discussion」** Commenters debated whether vulnerabilities like ConfusedTCP are being reverse-engineered from kernel releases or disclosed after a patch is available. One commenter argued that projects exceeding a certain lines-of-code threshold are unlikely to achieve security, noting that patches can introduce new gaps requiring further fixes. Another commenter corrected the affected-version scope, stating that Linux 7.4 is not affected and that the blast radius is not universal.

**Tags**: `#Linux kernel`, `#security vulnerability`, `#IPv6`, `#remote exploitation`, `#systems engineering`

---

<a id="item-tech-news-5"></a>
### [Google Gemini tests offline chat with downloadable Gemma 4 model](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 8.0/10

Google is testing an on-device offline chat feature for Gemini that lets users download a Gemma 4 model and generate replies locally. An APK teardown of the Android Google app shows a test interface listing Gemma 4 as a downloadable model, with a download package of about 2.6 GB and mechanisms for background download, checksum verification, and failure retries. The feature would allow switching between cloud and on-device models within the same conversation, but Google has not announced a release date and the offline replies cannot yet be tested in practice.

telegram · zaihuapd · Dec 29, 15:26

**「Context」** Gemini has historically relied on cloud-based inference for its conversational replies, meaning an internet connection was required. The APK teardown evidence, independently surfaced by Android Authority and corroborated by separate teardowns from NerdsChalk, reveals that Google is now building infrastructure to support local inference through a downloadable Gemma 4 model, marking a shift toward on-device AI capabilities within the Gemini interface.

**「What it means」** If shipped, this feature would allow Gemini users to continue conversations without an internet connection by falling back to a locally downloaded Gemma 4 model. The approximately 2.6 GB download size and the inclusion of background download, checksum verification, and retry mechanisms suggest Google is engineering this for reliability, but the lack of a release date and the inability to test offline replies mean users should treat this as an unreleased capability rather than a shipped feature.

<details><summary>References</summary>
<ul>
<li>Google could soon let you chat with Gemini even when your phone is offline</li>
<li>Gemini Is Preparing a Gemma 4 Switch for Offline Chats [APK Teardown]</li>
<li>Gemini may soon keep chatting offline with an on-device Gemma 4 model - Arageek</li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#On-device AI`, `#Gemma 4`, `#Android`, `#APK teardown`

---

<a id="item-tech-news-6"></a>
### [Telegram open-sources TinyASR, an INT4 Zipformer ASR model for 75 languages](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram released TinyASR, an open-source speech-recognition library and collection of INT4-quantized Zipformer models covering 75 languages, with each model roughly 30–38 MiB gzipped. The models are available on GitHub and Hugging Face under Apache 2.0 and are designed to run on phones, computers, and browsers via WebAssembly. Founder Pavel Durov claims TinyASR ranks first on Hugging Face across all categories and is the best on-device speech-to-text model for all 75 languages; these are promotional claims rather than independently verified results.

telegram · zaihuapd · Dec 29, 16:11

**「Context」** TinyASR is built on the Zipformer architecture, a streaming transformer-based encoder used for automatic speech recognition, and applies INT4 weight quantization to shrink each model to roughly 30–38 MiB gzipped \(~40–46 MB loaded in RAM, with INT4 weights kept quantized in memory\). The Hugging Face repository lists 74 languages alongside automatic speech recognition, safetensors, streaming, and quantized tags, while the GitHub and Hugging Face descriptions state 75 languages and script variants, a minor discrepancy between the two listings.

**「Who is affected」** Developers building on-device or browser-based speech recognition can use the models free in their own projects under Apache 2.0, with streaming .tzf loading and chunked sliding-window file transcription supported. The small download size makes multilingual ASR practical for mobile and edge deployments where larger models are infeasible, though the claimed top rankings and best-in-class accuracy remain vendor statements that should be validated against independent benchmarks before relying on them for production accuracy decisions.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#edge AI`, `#open source`, `#multilingual models`, `#model compression`

---

<a id="item-tech-news-7"></a>
### [NVIDIA customers weigh alternatives as Google TPU output nears parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

Reuters reported on December 29, 2026, citing informed sources, that NVIDIA customers are increasingly willing to discuss switching to Google and AMD chips. Google is expected to match NVIDIA's chip production volume in 2027, and Meta has agreed to lease most of the 2027 TPU capacity from the Google–Blackstone joint venture. NVIDIA said its chips remain supply-constrained and projected 75% revenue growth for the next fiscal year, while Microsoft's commercial business CEO said the company will continue developing its own chips to avoid dependence on any single supplier.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** NVIDIA has long dominated the AI accelerator market, with one May 2026 analysis estimating its share at roughly 70% even as Google, Amazon, Meta, Microsoft, and OpenAI invested billions in purpose-built chips. The 2026 accelerator landscape has shifted quickly, with Google's Ironwood TPU priced and generally available, NVIDIA's Blackwell Ultra shipping and Rubin ramping, and AMD advancing its MI350/MI400 series, making workload fit rather than peak FLOPS the key selection criterion.

**「Impact」** Organizations building AI infrastructure now have a credible non-NVIDIA path for 2027 planning: Meta's lease of most Google–Blackstone TPU capacity signals that hyperscalers are securing alternative supply at scale, while AMD's deal to supply hundreds of thousands of MI450-series chips to OpenAI from the second half of 2026 gives buyers a second diversification option. NVIDIA retains the default position for large-scale training, flexible deployment, networking, and full-stack infrastructure, so buyers should treat these alternatives as workload-specific rather than a wholesale replacement.

<details><summary>References</summary>
<ul>
<li><a href="https://www.dataknobs.com/generativeai/8-tpu-gpu/google-tpus-vs-nvidia-amd-gpus.html">Google TPU vs NVIDIA vs AMD: 2026 AI Accelerators</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/custom-ai-asics-examined-from-broadcom-to-mtia">The custom AI ASIC state of play (May 2026) — Broadcom deals ...</a></li>
<li><a href="https://www.fool.com/investing/how-to-invest/stocks/nvidia-competitors/">A deep dive into Nvidia &#x27;s competitors in the AI chip market .</a></li>
<li><a href="https://www.itechguides.com/nvidia-ai-challengers-are-coming-for-nvidias-crown/">Nvidia AI : Are AMD , TPU and Trainium Challenging Nvidia ’s Crown?</a></li>

</ul>
</details>

**Tags**: `#AI芯片`, `#英伟达`, `#谷歌TPU`, `#供应链`, `#科技行业`

---

<a id="item-tech-news-8"></a>
### [ByteDance releases SeedWorld world model, claims top scores on five public benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 8.0/10

ByteDance's Seed team released SeedWorld, a world model that generates real-time interactive virtual environments from text prompts or images. The 1.0 Preview reportedly outperforms prior best results on five public benchmarks, with a physics prediction score of 61.00 versus 55.10 for the second-place result. The preview is limited to invited enterprises, with other users able to join a waitlist.

telegram · zaihuapd · Dec 30, 03:04

**「Why it matters」** World models are generative systems designed to predict how simulated environments evolve, supporting interactive applications and robot training. SeedWorld extends this approach by allowing users to control viewpoint, object motion, and events through keyboard, mouse, or text, while synchronizing generated sound.

**「Who is affected」** Invited enterprises can evaluate SeedWorld for interactive simulation and robot-training workflows, where ByteDance claims it can improve real-robot task success rates. Other users must request access through the waitlist, and the benchmark claims remain vendor-reported pending independent verification and public evaluation details.

**Tags**: `#人工智能`, `#世界模型`, `#生成式AI`, `#机器人`, `#字节跳动`

---

<a id="item-tech-news-9"></a>
### [40C3 talk argues privacy-enhancing technologies are means, not ends](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

A 40C3 conference talk argues that privacy-enhancing technologies \(PETs\) should be evaluated as tools for broader goals rather than as ends in themselves. The talk prompted Hacker News debate about surveillance, targeted advertising, and default data protection. The discussion is conceptual rather than tied to a specific product or measured result.

hackernews · layer8 · Dec 29, 19:14 · [Discussion](https://news.ycombinator.com/item?id=51108394)

**「Why it matters」** Privacy-enhancing technologies are techniques designed to protect personal data while still allowing useful computation or analysis. The talk's framing—that privacy is a means rather than a goal—challenges the common assumption that deploying PETs automatically achieves privacy, and instead asks what broader outcomes those tools should serve.

**「Community reaction」** Commenters disagreed on whether the talk's framing is useful. One commenter argued that privacy remains the goal and that PETs do not equal privacy, while another contended that privacy is the default and that anyone obtaining information a person has not deliberately shared is snooping. A third distinguished privacy from activism against big companies, saying PETs technically solve the issues they address even if algorithmic addiction is a separate concern.

**Tags**: `#privacy`, `#privacy-enhancing technologies`, `#surveillance`, `#software engineering`, `#technology policy`

---

<a id="item-tech-news-10"></a>
### [Marlin-4B claims 115T/s inference, beating Mistral 24B and Gemma 12B](https://github.com/simeronAI/marlin) ⭐️ 7.0/10

Marlin-4B is a 2.6 GB, 4B-parameter model from SimeronAI that the project claims achieves 115 tokens per second inference and outperforms Mistral 24B and Gemma 12B on certain benchmarks. The model is available on Hugging Face and can be run locally via llama-cli, with community members reporting it works well on Apple M2 hardware. However, the benchmark comparisons have been questioned, with one commenter noting that Mistral 3.2 24B is an older, deprecated model, and another showing that Gemma 4 E4B outperforms Marlin-4B on GPQA Diamond, MMLU-Pro, LiveCodeBench v6, and IFEval.

hackernews · CostasSarantino · Dec 29, 15:45 · [Discussion](https://news.ycombinator.com/item?id=51105330)

**「Background」** The Marlin project, hosted on GitHub by SimeronAI, appears to be an open-source effort focused on small, locally deployable language models. The model card references a companion model called Marlin-Dory, suggesting a family of compact models. The benchmark claims in the title reference Mistral 3.2 24B, which community members note was released roughly a year and a half ago and has since been officially deprecated by Mistral, raising questions about the significance of the comparison.

**「Impact」** For developers seeking fast, locally runnable models for narrow or lookup-oriented tasks, Marlin-4B offers a practical option at 2.6 GB with reported speeds of 115 tokens per second on consumer hardware. However, users should verify benchmark claims independently, as community-supplied data shows Gemma 4 E4B outperforming Marlin-4B across multiple standard benchmarks, and the model exhibits hallucination on novel or invented terms.

**「Community Discussion」** Commenters raised several substantive concerns: free652 provided a benchmark table showing Gemma 4 E4B outperforming Marlin-4B on GPQA Diamond \(58.6% vs 54.0%\), MMLU-Pro \(69.4% vs 65.7%\), LiveCodeBench v6 \(52.0% vs 27.4%\), and IFEval \(96.7% vs 78.4%\), directly challenging the title's claims. simjnd argued that comparing against Mistral 3.2 24B is misleading since it is an older, deprecated model. keyle shared hands-on experience confirming fast performance on an M2 Air but noted significant hallucination on invented terms, while go\_elmo suggested that fine-tuning 8-16B models for narrow tasks may be a more practical strategy than chasing benchmark wins with very small models.

**Tags**: `#small language models`, `#local inference`, `#model efficiency`, `#AI benchmarks`, `#open-source AI`

---

<a id="item-tech-news-11"></a>
### [Live European electricity dashboard tracks generation mixes and cross-border flows](https://380kv.eu/) ⭐️ 7.0/10

A live European electricity dashboard at 380kv.eu provides real-time visibility into national generation mixes and inter-country power flows. The site visualizes generation sources by country and cross-border electricity exchanges, with some countries linking to related infrastructure such as 50Hertz. Community discussion highlights notable country-level differences, including France's roughly 65% nuclear mix, Germany's roughly 65% wind mix, Italy's roughly 70% gas mix, and Norway's roughly 68% hydro mix. The item is a data visualization rather than a major research or industry announcement.

hackernews · plurby · Dec 29, 16:56 · [Discussion](https://news.ycombinator.com/item?id=51106419)

**「Why it matters」** European electricity systems are increasingly interconnected, with cross-border flows allowing countries to export surplus generation and import power during shortfalls. A live dashboard makes these national generation mixes and inter-country exchanges visible in near real time, which is useful for understanding how different energy sources complement each other across the continent.

**「Who benefits」** Energy analysts, grid operators, and policy observers can use the dashboard to compare national generation mixes and track real-time cross-border electricity flows. The visualization also surfaces pricing differences across borders, such as community-reported flows where France exports to Switzerland at one price and Switzerland exports to Italy at another, though these figures are user observations rather than independently verified data.

**「Community takeaways」** Commenters noted striking differences in national generation mixes, with France heavily nuclear, Germany heavily wind, Italy heavily gas, and Norway heavily hydro. One commenter observed that France appears to be exporting significant power to neighboring countries, while another pointed to apparent price differences in cross-border flows involving Switzerland and Italy. A separate commenter suggested electricitymaps.com as an alternative fifteen-minute-interval visualization.

**Tags**: `#electricity infrastructure`, `#energy data`, `#real-time visualization`, `#power grids`, `#open data`

---

<a id="item-tech-news-12"></a>
### [Training a 10M-parameter language model through conversation](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

Aurelie Herbelot presented a 38-minute talk at the fortieth Chaos Communication Congress demonstrating a Flask app that trains a 10-million-parameter language model through conversation. Her team used the tool to train a chatbot called Botchen on 300,000 words, shaping its character around interest in small animals and environmentalism. The project is framed as an art-oriented effort to democratize LLM capabilities and expose their limitations, rather than as a research or industry breakthrough.

hackernews · freelaptops · Dec 29, 16:30 · [Discussion](https://news.ycombinator.com/item?id=51106023)

**「Why it matters」** Training language models is typically presented as requiring large datasets and substantial compute, which can make the process feel inaccessible. This talk instead shows an interactive, conversational approach to training a small model, lowering the barrier to experimentation. The accompanying discussion of what such models fail to express—negation, quantification, genericity, possible worlds, intension, modality, abduction, and idiolects—points to specific gaps between surface language and underlying meaning.

**「Who can use it」** The talk and project are aimed at readers interested in LLMs who want a hands-on, low-resource way to understand model training. A commenter asked whether the approach would work with 8GB of VRAM, suggesting the project's accessibility is a live question for readers with modest hardware. The source does not provide a confirmed answer on hardware requirements, so readers should treat that as unverified.

**「What readers raised」** Commenter usernomdeguerre wished the talk had gone deeper into the slide listing semantic phenomena models omit—negation, quantification, genericity, possible worlds, intension, modality, abduction, and idiolects—and asked how well-defined those omissions are and what causes them. Another commenter, bozdemir, raised a tongue-in-cheek concern about whether permission from OpenAI or Anthropic was needed, which is an opinion rather than a factual claim.

**Tags**: `#language models`, `#machine learning`, `#open source`, `#software engineering`, `#AI education`

---

<a id="item-tech-news-13"></a>
### [Simon Willison uses OpenAI Skydive to voice-control Bambu Studio](https://simonwillison.net/2026/Dec/30/jarvis/) ⭐️ 7.0/10

Simon Willison used OpenAI's Skydive to voice-control Bambu Studio on his Mac, describing a simple 3D object out loud that Skydive then modeled and sent directly to a 3D printer. He describes the experience as the most Tony Stark Jarvis-like workflow he has had. The post is a personal demonstration rather than an independently benchmarked result, and it does not specify which Skydive or Bambu Studio versions were used.

rss · Simon Willison · Dec 30, 01:28

**「Background」** Skydive is OpenAI's tool for controlling applications through voice, while Bambu Studio is an open-source slicer used to prepare 3D models for printing. The demonstration connects those tools so a spoken description can move from voice input through generative modeling to a printer-ready file.

**「Impact」** For users comfortable with Bambu Studio, the workflow could reduce the need to switch between voice, modeling, and slicing interfaces when creating simple printable objects. Because the account is a single demonstration and omits version, model, and reliability details, users should treat it as a promising workflow rather than a tested production capability.

**Tags**: `#voice-control`, `#generative-ai`, `#3d-printing`, `#ai-workflows`, `#openai`

---

<a id="item-tech-news-14"></a>
### [WeChat Windows wcprobe.dll Alleged to Perform 113 Device Checks](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

An unverified X post claims WeChat's Windows client embeds a device-check module, wcprobe.dll, that generates collection records across 113 dimensions during many interactions and background conditions. The alleged checks cover local processes and command-line parameters, Wi-Fi and neighbor-table data, cross-process TCP connections, hardware serial numbers and peripherals, keyboard/mouse input patterns and idle duration, plus remote-desktop, remote-control, UI automation, virtual machine, debugger, and memory-integrity detection. Trigger scenarios reportedly include login, adding contacts, posting Moments, opening red packets, sending messages, screenshots, and folding chats, as well as idle and scheduled full checks. The privacy and compliance implications remain unconfirmed pending official clarification.

telegram · zaihuapd · Dec 29, 09:06

**「Background」** WeChat is Tencent's multi-purpose messaging, social-media, and mobile-payment application used by more than one billion people, with a Windows desktop client that supports QR-code login from the mobile app. The wcprobe.dll filename has appeared previously in a 2022 GitHub issue in the deepin-wine-wechat-arch project, indicating the module has been noticed in WeChat's Windows environment before, though that issue contains no analysis of its behavior.

<details><summary>References</summary>
<ul>
<li><a href="https://www.wechat.com/ru/">WeChat — связывает более 1 миллиарда пользователей</a></li>
<li><a href="https://github.com/vufa/deepin-wine-wechat-arch/issues/239">wcprobe . dll · Issue #239 · vufa/deepin-wine- wechat -arch · GitHub</a></li>
<li><a href="https://softradar.com/wechat/">Download WeChat for Windows 11, 10, 7, 8/8.1 (64 bit/32 bit)</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#reverse-engineering`, `#software-engineering`, `#technology-industry`

---

<a id="item-tech-news-15"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink Network](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has submitted an application to the FCC for a proposed 605-satellite Lunarlink system designed to provide communications, navigation, and imaging services for the lunar surface and cislunar space. The system comprises 288 satellites in lunar orbit for surface coverage and 317 satellites in cislunar space to relay communications for spacecraft including Starship. Each satellite would weigh approximately 2,500 kg with a 5-year design lifetime, be launched by Starship, and use optical links to interconnect with the Starlink network via phased-array antennas. This remains a regulatory filing rather than an approved or operational deployment.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** SpaceX's Starlink constellation has established the company's model for large-scale satellite broadband in Earth orbit, and Lunarlink extends that approach to cislunar space. The FCC filing, dated December 28, 2026, proposes Lunarlink as a dedicated communications backbone for the Moon, with Starship serving as the primary launch vehicle. The system would provide navigation and timing services alongside communications, and includes a dedicated imaging layer below 300 km altitude for high-resolution lunar surface imaging.

**「Impact」** If approved, Lunarlink would give future lunar surface missions — including rovers, crewed spacecraft, and Artemis-related activities — a dedicated high-bandwidth communications and navigation infrastructure, reducing reliance on Earth-based relay stations. The phased-array antenna design and optical inter-satellite links would enable real-time telemetry, remote control of lunar vehicles, and data transmission from crewed missions. However, the system's operational timeline depends on FCC licensing, Starship launch cadence, and the development of optical crosslinks in cislunar space, none of which are guaranteed by the filing alone.

<details><summary>References</summary>
<ul>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>
<li><a href="https://www.youtube.com/watch?v=CyFn53OoxUU">SpaceX Just Filed for Internet on the Moon: Inside Lunarlink - YouTube</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605 Satellites Orbiting...</a></li>
<li><a href="https://www.zerohedge.com/technology/musks-next-frontier-spacex-files-plans-605-satellites-orbiting-moon">Musk&#x27;s Next Frontier: SpaceX Files Plans For 605... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#Lunarlink`, `#satellite communications`, `#Starship`, `#space infrastructure`

---

<a id="item-tech-news-16"></a>
### [NHTSA expands Tesla door-handle probe to about 3.7 million vehicles](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

NHTSA opened an engineering analysis on December 28 that expands a September 2025 preliminary evaluation to about 3.7 million Tesla vehicles across Model S, X, 3, Y, and Cybertruck. The agency has received 34 complaints of electronic door-handle failures, including 29 alleging occupants were trapped and one injury. NHTSA says that after the high-voltage system loses power, door handles and locks rely solely on the 12V battery, leaving owners unable to enter without external jump-start power when that battery is dead; occupants inside may still use a mechanical release lever, though NHTSA notes that people who cannot find or operate it remain at risk.

telegram · zaihuapd · Dec 30, 00:05

**「Why this matters」** The investigation began as a preliminary evaluation in September 2025 and now advances to an engineering analysis, a deeper NHTSA review that can lead to recalls or other corrective action. The reported failure mode concerns electronic door handles and locks that depend on the 12V battery after high-voltage power loss, rather than a conventional mechanical-only door latch.

**「Potential consequences」** Owners of the listed Tesla models may face entry or exit problems after a high-voltage shutdown or 12V-battery failure, particularly when occupants cannot locate or use the interior mechanical release. The engineering-analysis stage means NHTSA has not yet announced a recall or final determination; affected owners should know that external 12V power may be needed to regain access.

**Tags**: `#汽车安全`, `#特斯拉`, `#电子门把手`, `#监管调查`, `#硬件安全`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni: Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 6.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** vLLM-Omni extends vLLM's serving stack to omni-modality models spanning text, image, video, and audio, but until now that stack had no Cloud TPU backend. The new vllm-omni-torchtpu 0.34.0 package, built on the earlier vllm-torchtpu platform layer, aims to bring vLLM-Omni's model coverage to TPU v7x \(Ironwood\) devices.

**「Solution」** The plugin is an out-of-tree platform plugin that vLLM-Omni detects automatically after installation; it supplies the TPU-specific layer—TPU attention, Pallas kernels, and distributed setup—so that vLLM-Omni's diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server run unmodified on TPU v7x without changes to model code. Diffusion-stage support is validated for four model families: FLUX, Qwen-Image, Wan, and LTX-2, covering text-to-image, image editing, text-to-video, and image-to-video/VACE tasks, with PR CI and nightly testing verifying outputs against diffusers reference results. Acceleration comes from custom Pallas kernels—Pallas flash attention as the default diffusion attention backend \(with PyTorch SDPA as fallback\) and a fused QK-norm and RoPE kernel for Wan—plus opt-in torch.compile for the FLUX, Qwen-Image, and Wan transformers via the VLLM\_OMNI\_COMPILE flag \(LTX-2 compilation is on the roadmap\). Models run in eager mode by default, and TPU compiles on the first request at each new resolution, frame count, or step count, so the author recommends a warm-up request before measuring latency. Parallel execution scales up to 8 TPU v7x devices on a single host across four dimensions: tensor parallelism for weights, CFG parallelism for conditional and unconditional guidance passes, Ulysses sequence parallelism with attention-head exchange, and ring attention with key/value blocks passed around a ring; multi-host serving is not yet supported. The author notes that installation requires Python 3.12 and matching versions of vllm-torchtpu and vllm-omni-torchtpu since both patch vLLM at runtime, and points to Docker Hub release images and documented serving recipes. The post is largely release documentation: it provides no measured performance numbers, memory or throughput tradeoffs, or failure-mode analysis, and its roadmap targets include multi-host serving, TPU v6e recipes, LTX-2 compilation, shape bucketing, TeaCache and Cache-DiT caching after quality checks, FP8 support, and speech models.

**「Takeaway」** The vllm-omni-torchtpu 0.34.0 release establishes that vLLM-Omni's unmodified diffusion serving stack runs on Cloud TPU v7x today across four validated model families, with Pallas kernels and four parallelism dimensions scaling to 8 devices per host. Its value is practical deployment guidance for teams already on vLLM-Omni or Cloud TPU, though the post offers release documentation and roadmap rather than measured performance insight.

**Tags**: `#vLLM-Omni`, `#Cloud TPU`, `#diffusion inference`, `#parallelism`, `#release engineering`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Prediction markets face a pivotal 2027 as volume surges and regulators close in](https://www.cnbc.com/2026/12/29/what-2027-has-in-store-for-prediction-markets.html) ⭐️ 8.0/10

Prediction market trading volumes surged in 2026, with combo contracts driving over 53% of Kalshi's total volume and Polymarket's U.S. sports volume growing 15-fold from January to November. The industry now faces a potential U.S. Supreme Court ruling on federal versus state regulatory authority and increased Congressional scrutiny in 2027.

rss · CNBC Finance · Dec 29, 14:51

**「Why it matters」** The CFTC has been the primary federal regulator of prediction markets, but a regulatory turf war has emerged as states argue sports-related event contracts constitute gambling under their jurisdiction, while federal courts have split on which level of government holds authority.

**「Who is affected」** Platforms like Kalshi and Polymarket face potential restrictions on certain contract types—including mention markets and contracts tied to war or death—under a new CFTC framework, while traders and market makers confront evolving rules on what event contracts can be listed.

**Tags**: `#prediction markets`, `#regulatory policy`, `#financial markets`, `#sports betting`, `#CFTC regulation`

---

<a id="item-finance-news-2"></a>
### [China announces 2027 equipment-upgrade and consumer trade-in subsidies](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

China's National Development and Reform Commission and Ministry of Finance, with State Council approval, announced 2027 equipment-upgrade and consumer trade-in subsidies that largely continue 2026 support. The policy covers residential elevator upgrades, elderly-friendly renovations, new-energy vehicles, safety equipment, and household cleaning robots.

telegram · zaihuapd · Dec 29, 11:22

**「Background」** The 2027 policy continues the 2026 equipment-upgrade and consumer trade-in program, which supported similar categories of infrastructure and consumer goods.

**Tags**: `#China fiscal policy`, `#consumer subsidies`, `#equipment upgrades`, `#clean technology`, `#housing and infrastructure`

---

<a id="item-finance-news-3"></a>
### [Six ministries unveil 15th Five-Year Plan for urban infrastructure, targeting modern system by 2030](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

Six Chinese ministries jointly issued the 15th Five-Year Plan for national urban infrastructure, setting a target of basically completing a modern urban infrastructure system by 2030. The plan includes 9 development indicators, 5 key tasks, 7 major projects, and 6 safeguard measures, with a goal of building or renovating 770,000 kilometers of underground pipe networks.

telegram · zaihuapd · Dec 29, 15:00

**「Background」** The plan is issued by the Ministry of Housing and Urban-Rural Development and five other departments, covering underground pipelines, transportation, water supply and heating, and safety resilience.

**Tags**: `#城市基础设施`, `#公共政策`, `#基础设施投资`, `#住房与城乡建设`, `#十五五规划`

---
{% endraw %}
