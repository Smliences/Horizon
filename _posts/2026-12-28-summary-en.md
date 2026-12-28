---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

{% raw %}
> From 29 items, 16 important content pieces were selected

---

**Technology News**
1. [OpenAI claims its AI has proven a stronger form of the BSD conjecture](#item-tech-news-1) ⭐️ 9.0/10
2. [JSON Huang: GPU-accelerated JSON parsing algorithm explained](#item-tech-news-2) ⭐️ 8.0/10
3. [Essay argues concentrated AI control could restrict research and independence](#item-tech-news-3) ⭐️ 8.0/10
4. [Nvidia's AI chips now use 6–9% of world EUV capacity, up from 1% in 2023](#item-tech-news-4) ⭐️ 8.0/10
5. [Armin Ronacher's end-of-year review on agentic engineering and open source](#item-tech-news-5) ⭐️ 8.0/10
6. [SK Hynix starts early mass production of 32 GB HBM4E](#item-tech-news-6) ⭐️ 8.0/10
7. [Trump declines to sign chip export-control bill, which becomes law Jan. 1](#item-tech-news-7) ⭐️ 8.0/10
8. [Japan relaxes driverless vehicle safety standards, exempting steering wheels from Dec 27](#item-tech-news-8) ⭐️ 8.0/10
9. [40th Chaos Communication Congress talks and livestreams](#item-tech-news-9) ⭐️ 7.0/10
10. [Tinyapps.org catalogs sub-1.44MB Windows and Mac software](#item-tech-news-10) ⭐️ 7.0/10
11. [New collision attacks reach 38 steps of SHA-512](#item-tech-news-11) ⭐️ 7.0/10
12. [Alex Chan publishes Git repos via static site generator using dumb protocol](#item-tech-news-12) ⭐️ 7.0/10
13. [Antigravity Opens One-Click Cloud Deployment for All Users](#item-tech-news-13) ⭐️ 7.0/10
14. [Zhiyuan's AGIBOT to launch humanoid robot NORA as 'world's first embodied idol'](#item-tech-news-14) ⭐️ 7.0/10
15. [Google DeepMind deploys cryptanalysis safeguards for Gemini Carbon and Neon](#item-tech-news-15) ⭐️ 7.0/10

**Financial News**
1. [China's industrial profits rise 14.8% in first 11 months of 2026](#item-finance-news-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI claims its AI has proven a stronger form of the BSD conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 9.0/10

OpenAI says its internal AI has proven a stronger form of the Birch and Swinnerton-Dyer \(BSD\) conjecture, one of the seven Millennium Prize Problems, and has published the proof materials on GitHub. The result follows a weaker-form proof the company announced on December 19, just six days earlier. Both proofs still require independent review and verification, and the model reportedly introduced two new mathematical theories during the process, one spanning four companion papers.

telegram · zaihuapd · Dec 27, 13:53

**「Why this matters」** The BSD conjecture is one of the seven Millennium Prize Problems, a set of famously difficult open questions in mathematics for which the Clay Mathematics Institute offers a $1 million prize for a correct solution. A proof of even a weaker form, followed within days by a stronger form, would be an extraordinary pace for a problem that has resisted mathematicians for decades.

**「What to watch」** The decisive next step is independent verification of the published proof materials. London mathematics professor Abhishek Saha has said the work shows signs of recursive self-improvement, but until the mathematical community confirms the proof, the claim remains an unverified company assertion rather than an established result.

**Tags**: `#人工智能`, `#数学研究`, `#千禧年难题`, `#形式化证明`, `#递归自我改进`

---

<a id="item-tech-news-2"></a>
### [JSON Huang: GPU-accelerated JSON parsing algorithm explained](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 8.0/10

A technical article introduces JSON Huang, an algorithm for parsing JSON on GPUs using parallel prefix-sum techniques, with performance comparisons against the CPU-based simdjson parser. The author is transparent about benchmarking limitations and notes that the work is partly motivated by showcasing the \`pleasant\` parser available at github.com/friendlymatthew/pleasant. Community commenters raise practical concerns about data transfer overhead for small documents and note prior work in the form of cuJSON, a GPU JSON parser published at ASPLOS.

hackernews · matthewmatthew · Dec 27, 16:51 · [Discussion](https://news.ycombinator.com/item?id=51075712)

**「Background」** JSON \(JavaScript Object Notation\) is a lightweight, text-based data interchange format based on a subset of JavaScript, widely used for transmitting structured data between systems. Parsing JSON efficiently has long been a performance-critical task, with CPU-based parsers like simdjson using SIMD instructions to achieve high throughput. GPU-based parsing is an emerging approach that leverages massively parallel architectures to accelerate this workload, though it introduces challenges such as data transfer overhead between host and device memory.

**「Impact」** For practitioners working with large JSON datasets, GPU-based parsing could offer throughput and energy-efficiency gains over CPU parsers like simdjson, particularly when data can remain GPU-resident. However, commenters note that for small documents, data transfer overhead will likely negate any GPU advantage, making the practical threshold for large files and batches a key open question. The existence of cuJSON, an ASPLS '26 paper with published code and a Python package, indicates that GPU JSON parsing is an active research area with competing implementations.

**「Community Discussion」** Commenter ashvardanian reports real-world GPU JSON parsing experience using StringZilla v6 with SIMD CPU and GPU backends \(NVIDIA, AMD, Apple\) in their UStore DBMS engine to bridge OLTP and OLAP workloads. Commenter resarytrew cautions that without measurements accounting for data transfer overhead, the work remains a demonstration of parallel scan rather than a practical solution for small documents. Commenter yangrq questions whether the approach reinvents cuJSON, which already has an ASPLOS paper and published code.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/JSON">JSON - Wikipedia</a></li>
<li><a href="https://www.json.org/json-en.html">JSON</a></li>
<li><a href="https://www.w3schools.com/whatis/whatis_json.asp">What is JSON - W3Schools</a></li>
<li><a href="https://github.com/AutomataLab/cuJSON">AutomataLab / cuJSON : cuJSON : A Highly Parallel JSON Parser for...</a></li>
<li><a href="https://pypi.org/project/cujson/">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>
<li><a href="https://packages.ecosyste.ms/registries/pypi.org/packages/cujson">GPU JSON and JSON Lines parsing with cuJSON ( ASPLOS &#x27;26)</a></li>

</ul>
</details>

**Tags**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance optimization`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Essay argues concentrated AI control could restrict research and independence](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 8.0/10

Josh Strange published an essay arguing that concentrated control over AI could limit research and opportunity, framing access and independence as important social and technological concerns. The piece sparked substantial discussion on Hacker News about equality, independence, and civil disobedience. The author noted he cut a section arguing frontier models deserve to be in the public domain and may write a separate post on that topic.

hackernews · joshstrange · Dec 27, 15:02 · [Discussion](https://news.ycombinator.com/item?id=51074546)

**「Context」** The essay responds to a broader debate about whether AI access should remain open or become concentrated among a small number of corporate labs. A referenced Twitter screenshot showed mathematician Terrance Tao asking questions of an open model, which one commenter cited as evidence that useful AI access may already be narrowing.

**「Who is affected」** Researchers and independent developers who rely on open or accessible AI models may face reduced ability to conduct work if access becomes concentrated behind a handful of corporate gatekeepers. One commenter argued the practical response is to maintain the ability to switch between providers rather than depend on any single lab's rules.

**「Community debate」** Commenters disagreed on whether equality or independence is the more realistic goal, with one arguing that reducing dependence on a dominant provider is more feasible than directly competing with it. Others strongly endorsed the essay's argument that unjust laws have historically been changed through civil disobedience, with one commenter writing 'Law is not justice.' The author engaged directly in the thread.

**Tags**: `#artificial intelligence`, `#technology policy`, `#open source`, `#corporate concentration`, `#software engineering`

---

<a id="item-tech-news-4"></a>
### [Nvidia's AI chips now use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 8.0/10

Nvidia's AI chips now consume an estimated 6–9% of global EUV lithography capacity, up from about 1% in 2023, according to Epoch AI's data analysis. The figure reflects how AI hardware demand is concentrating access to advanced semiconductor manufacturing, with one commenter noting that roughly half of EUV capacity is tied to HBM production used almost exclusively by AI data centers. The analysis is based on Epoch AI's own estimates rather than a directly published ASML breakdown.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Why EUV capacity matters」** EUV lithography uses 13.5 nm extreme ultraviolet light to pattern the most advanced integrated circuits, and ASML is effectively the sole supplier of EUV systems, making it a critical bottleneck for leading-edge chip production. ASML's 2026 low-NA EUV capacity is estimated at around 65 systems, with a planned 30% expansion for 2027. Nvidia's rising share of that capacity tracks the broader AI chip buildout that has driven ASML's 2026 revenue forecast to €43–45 billion.

**「Consequences for the industry」** The concentration of EUV capacity around AI chip and HBM production means that non-AI customers—consumer CPUs, GPUs, and other leading-edge logic—face a shrinking share of the most advanced manufacturing. For startups and hardware innovators who traditionally relied on commodity hardware, this super-capital-intensive allocation pattern creates a more asymmetric playing field, as one commenter on the original post argued. Organizations planning advanced chip projects should factor in that EUV access is increasingly contested by AI demand.

**「Community reaction」** Commenters raised concerns about ASML's monopoly position as a single point of failure for the AI industry, with one noting that 'one could slow AI down by taking out a single company.' Another highlighted that 50% of EUV capacity going to HBM—used solely by AI data centers—is 'startling and worrying' because it blocks the usual startup innovation path through commodity hardware. A separate commenter questioned what the remaining 91% of capacity serves, noting that CPUs, GPUs, and bitcoin miners were the only uses they expected for leading-edge silicon.

<details><summary>References</summary>
<ul>
<li><a href="https://www.publish0x.com/cryptocurrencies-and-stocks-articles/asml-one-of-the-most-critical-companies-in-the-ai-race-xjyvlvm">ASML : One of the Most Critical Companies in the AI Race</a></li>
<li><a href="https://singularity.kiwi/asml-q2-2026-raises-forecast-euv-capacity-2026/">ASML Just Raised Its 2026 Forecast to €45 Billion... | Singularity.Kiwi</a></li>
<li><a href="https://en.wikipedia.org/wiki/EUV_lithography">EUV lithography - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI hardware`, `#semiconductors`, `#EUV lithography`, `#supply chain`, `#data centers`

---

<a id="item-tech-news-5"></a>
### [Armin Ronacher's end-of-year review on agentic engineering and open source](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 8.0/10

Armin Ronacher published an end-of-year review examining the current state of agentic engineering and what he believes needs to come next, with Simon Willison amplifying its central concern. Ronacher argues that the open source and free software communities won the fight for freely available software under liberal licenses, but now face a dramatically different environment where large language models are trained on open information while the doors are closing behind the companies that came first. He warns that this technology is about to have a painful impact on the communities he calls home—Python, Rust, and JavaScript alike—and expresses regret that many of the people whose voices and experience are most needed to guide the transition are opting out of the conversation.

rss · Simon Willison · Dec 27, 11:54

**「Context」** Agentic engineering refers to the practice of using AI coding agents to write, review, and maintain software, a shift that has rapidly changed how open source projects are developed and maintained. Ronacher, known for creating Flask and other widely used Python tools, frames his review against the backdrop of the long-running open source fight for freely available software under liberal licenses, arguing that the values that community fought for are both being threatened and, in some ways, being fulfilled by the current LLM-driven reconfiguration of software labor.

**「What it means」** For open source maintainers and contributors, Ronacher's review raises a concrete concern: as AI coding agents reshape how software is produced, the communities that built and sustained open source projects risk losing the experienced voices needed to guide how these tools are adopted responsibly. His observation that many former colleagues have already opted out of the conversation suggests that project leadership may need to actively work to keep veteran contributors engaged as the labor landscape shifts.

**Tags**: `#agentic-engineering`, `#open-source`, `#software-engineering`, `#AI`, `#community`

---

<a id="item-tech-news-6"></a>
### [SK Hynix starts early mass production of 32 GB HBM4E](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix announced on December 27 that it has completed development of HBM4E and begun mass production ahead of its original schedule, starting with an eight-layer 32 GB version built from eight vertically stacked 32 Gb DRAM dies. The product uses sixth-generation 10 nm-class DRAM, a 12 nm base die, and Advanced MR-MUF packaging, delivering over 16 Gbps per pin and more than 20% better power efficiency than HBM4. Bloomberg reports the move comes as competition with Samsung Electronics intensifies in supplying AI accelerator memory.

telegram · zaihuapd · Dec 27, 06:06

**「Context」** HBM4E is SK Hynix's next-generation high-bandwidth memory for AI accelerators, following the HBM4 generation it is measured against for efficiency gains. The company had already begun sampling a 12-layer 48 GB version of HBM4E in June, making the eight-layer 32 GB version the first to reach mass production. Bloomberg and The Straits Times both frame the early production start as SK Hynix's response to intensifying rivalry with Samsung Electronics for AI data-center memory supply.

**「Who is affected」** AI accelerator makers evaluating next-generation memory now have an early production HBM4E option with over 16 Gbps per pin and 20% better power efficiency than HBM4, which matters for power-constrained AI data centers. The early production start gives SK Hynix a head start over Samsung in the next-generation AI memory market, where competition for each customer's AI semiconductor is expected to intensify. The supplied source is a Telegram summary of the Bloomberg report, so the technical claims should be verified against the original reporting.

<details><summary>References</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry">SK Hynix Starts Mass Output of HBM 4 E Early Amid... - Bloomberg</a></li>
<li><a href="https://www.straitstimes.com/business/sk-hynix-starts-hbm4e-chip-production-as-samsung-rivalry-intensifies">SK Hynix starts HBM 4 E chip production | The Straits Times</a></li>
<li>HBM4E Analysis: SK hynix Bets on Speed over Capacity - i10X News</li>
<li>AJP Factbox: SK hynix&#x27;s HBM4E outpaces earlier AI memory chips | Aju Press</li>
<li>SK Hynix Begins Mass Production of HBM4E, Intensifying AI Memory Competition</li>

</ul>
</details>

**Tags**: `#AI hardware`, `#HBM memory`, `#semiconductors`, `#SK Hynix`, `#data-center infrastructure`

---

<a id="item-tech-news-7"></a>
### [Trump declines to sign chip export-control bill, which becomes law Jan. 1](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Trump said he would not sign the Export Control Modernization Act of 2026, calling it unnecessary and harmful to U.S.-China relations, but also said he would not veto it, so the bill becomes law automatically on Jan. 1, 2027. The legislation would write chip-performance thresholds into federal law, ban exports of Nvidia Blackwell-class AI chips to China, and add tracking, remote-compute licensing, foundry-capacity limits, allied-equipment controls, and penalties of up to $1.2 million or four times transaction value per violation. Samsung Electronics and SK Hynix memory fabs operating in China would receive exemptions, though they would still need annual equipment licenses.

telegram · zaihuapd · Dec 28, 01:01

**「Why it matters」** U.S. restrictions on advanced chips and semiconductor equipment have largely operated through Commerce Department administrative rules, which gave the executive branch broad discretion to tighten or loosen them. The new act would replace that approach with statutory thresholds and require congressional action to relax controls, while extending oversight to third-country transshipment, cloud-based access to U.S. chips, and maintenance services for already-sold equipment.

**「Who is affected」** Chipmakers, cloud providers, foundries, and equipment-service companies face a more restrictive compliance environment: controlled chips would require location-verification mechanisms, remote access by entities in countries of concern would need Commerce licensing within 60 days, and exports of a controlled model to China and Macau could not exceed 50% of its U.S. deliveries. Allies would have 150 days, extendable by up to 90 days, to align their rules or risk broader U.S. extraterritorial controls, while the European Commission and the Dutch government criticized those extraterritorial provisions.

**Tags**: `#AI chips`, `#export controls`, `#semiconductor supply chain`, `#U.S.-China technology policy`, `#cloud computing`

---

<a id="item-tech-news-8"></a>
### [Japan relaxes driverless vehicle safety standards, exempting steering wheels from Dec 27](https://claypier.com/mlit-driverless-vehicle-safety-standards) ⭐️ 8.0/10

Japan's Ministry of Land, Infrastructure, Transport and Tourism \(MLIT\) announced on December 25 that, effective December 27, vehicles without a driver's seat are exempted from requirements for steering wheels, pedals, and mirrors. The exemption applies only to vehicles whose manual driving speed does not exceed 6 km/h, and the exemption from collision occupant-protection standards applies only to driverless trucks; passenger cars and buses must still meet those standards. The revision also introduces UN Level 3 and Level 4 autonomous driving standards, requiring safety no lower than that of a competent and careful human driver; the standards apply to new vehicles from January 30, 2027, and to vehicles continuing production from September 1, 2028.

telegram · zaihuapd · Dec 28, 02:34

**「Context」** The revision follows safety rules for vehicles without manual controls that were agreed in June at the World Forum for Harmonization of Vehicle Regulations, the United Nations body known as WP.29.

<details><summary>References</summary>
<ul>
<li><a href="https://www.driverless.news/article/japan-mlit-steering-wheel-free-certification">Japan Moves to Certify Driverless Cars Without Steering Wheels or...</a></li>

</ul>
</details>

**Tags**: `#autonomous vehicles`, `#AI regulation`, `#robotics`, `#transportation systems`, `#policy`

---

<a id="item-tech-news-9"></a>
### [40th Chaos Communication Congress talks and livestreams](https://events.ccc.de/congress/2026/infos/startpage.html) ⭐️ 7.0/10

The 40th Chaos Communication Congress \(40c3\) program and livestreams are now available, with Hacker News users pointing attendees to talks on fuzzing, formal verification in Lean, and routing. The livestreams are hosted at streaming.media.ccc.de/40c3/. Commenters note that talk selection feels thinner than in past years, and one user asks the NewPipie app team to improve event discovery beyond a randomly ordered list.

hackernews · sebastian\_z · Dec 27, 15:05 · [Discussion](https://news.ycombinator.com/item?id=51074580)

**「Context」** The Chaos Communication Congress is a recurring hacker conference organized by the Chaos Computer Club, known for security research, systems talks, and open-source community participation. The Hacker News thread serves as a discovery resource for the 40th edition's program and livestreams rather than announcing a new technology.

**「Community reaction」** Commenters shared specific talk recommendations, including Pizlo's talk at 19:55, "Routing ohne CPU," "Fuzzing is not dead," and "Formal verification in Lean," while one user expressed disappointment at the shrinking selection of interesting talks. These are individual opinions, not an assessment of the full program.

**Tags**: `#Chaos Communication Congress`, `#security research`, `#formal verification`, `#fuzzing`, `#open source`

---

<a id="item-tech-news-10"></a>
### [Tinyapps.org catalogs sub-1.44MB Windows and Mac software](https://tinyapps.org/) ⭐️ 7.0/10

Tinyapps.org is a catalog of Windows and Mac software under 1.44MB, a size limit tied to the capacity of a double-sided high-density 3.5-inch floppy disk. The catalog includes historical applications such as Anim8or, a 1.19MB 3D animation tool for Windows 98 whose newer versions exceed 4MB. Community discussion also highlights an actively developed open-source effort, MilkTea, aimed at making native sub-1MB applications easier to build.

hackernews · \_mpn\_ · Dec 27, 13:45 · [Discussion](https://news.ycombinator.com/item?id=51073734)

**「Why the limit matters」** The 1.44MB threshold reflects the storage capacity of a double-sided high-density 3.5-inch floppy disk, allowing a program or installer to fit on a single disk. In the mid-1990s, shareware distributed over 28.8Kbps modems was commonly constrained to similarly small sizes.

**「Who it affects」** Developers interested in minimal native applications can explore the catalog for historical examples and examine MilkTea, a work-in-progress TUI framework that also supports desktop and mobile builds under 2MB. The project is still under development and feedback is being sought.

**「Community perspectives」** Commenters connected the catalog to 1990s shareware distribution, noting that many applications were under 2MB because they were downloaded over 28.8Kbps modems. Others pointed to Anim8or's growth from 1.19MB to more than 4MB and referenced a related nine-year-old Hacker News discussion.

**Tags**: `#software engineering`, `#minimalism`, `#open source`, `#computer systems`, `#technology history`

---

<a id="item-tech-news-11"></a>
### [New collision attacks reach 38 steps of SHA-512](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

A new ePrint paper reports practical collision attacks on 38-step reduced-round SHA-512, extending the previous best of 28 steps and cutting the cost of a 38-step collision from 2^99 to 2^53.58 compressions \(about 1,479 V100-hours\). The attack does not break the full 80-step SHA-512, and the authors report that the methods also apply to SHA-256 at 38–39 steps.

hackernews · quantumauditlab · Dec 27, 11:10 · [Discussion](https://news.ycombinator.com/item?id=51072633)

**「Why it matters」** SHA-512 is a Merkle–Damgård hash function specified with 80 internal steps, and collision resistance is the property that makes it suitable for digital signatures and integrity checks. Reduced-round collision attacks are a standard way to measure how much security margin remains: each additional broken step narrows the gap between the weakened variant studied in the lab and the full algorithm used in production.

**「Practical takeaway」** No deployed system is affected because the attack targets a truncated 38-step version rather than the full 80-step SHA-512 used in practice. The result is still a warning for security engineers: the margin between the best known attack and the full algorithm has narrowed from 52 to 42 steps in about a year, so designs that lean on SHA-2's full security margin or that use reduced-round variants should be reviewed.

**「Reader debate」** Commenters split between treating the result as routine cryptanalysis and reading it as evidence that AI-assisted methods are accelerating attacks: one commenter called the two-year progress from 28 to 38 steps "striking" and linked it to AI-assisted cryptanalysis, while another argued SHA-256/SHA-512 have survived 25 years and that 38-round attacks are "nowhere near practical". A third commenter highlighted the sharp cost cliff between 38 and 39 steps \(2^53.58 to 2^93.01 compressions\) as the paper's most interesting finding.

**Tags**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#security engineering`, `#AI-assisted cryptanalysis`

---

<a id="item-tech-news-12"></a>
### [Alex Chan publishes Git repos via static site generator using dumb protocol](https://simonwillison.net/2026/Dec/27/git-repos-static/) ⭐️ 7.0/10

Alex Chan migrated their public projects from GitHub to self-hosted static hosting by using Git's dumb protocol, which serves a read-only repository copy as static files over HTTP. The approach is enabled by a static site generator and provides an alternative to relying on GitHub for public repository hosting. The work was highlighted by Simon Willison and discussed on Lobste.rs.

rss · Simon Willison · Dec 27, 12:25

**「Background」** Git's dumb protocol is a transfer protocol documented in Git's internals that allows a repository to be served as plain static files over HTTP without a Git-aware server. This makes it possible to host public repositories on any static file host, though the resulting access is read-only.

**Tags**: `#git`, `#static-site-generators`, `#open-source`, `#web-hosting`, `#developer-tools`

---

<a id="item-tech-news-13"></a>
### [Antigravity Opens One-Click Cloud Deployment for All Users](https://x.com/_mohansolo/status/2136898716070227969) ⭐️ 7.0/10

Google DeepMind's Varun Mohan announced that all Antigravity users can now deploy applications directly from a Google Cloud remote agent without configuring local cloud tooling. Eligible Google AI Pro or Ultra personal accounts can deploy up to 10 online applications for free without binding a credit card. The system automatically configures Cloud Run, Firestore, and Google sign-in, then generates a shareable HTTPS link.

telegram · zaihuapd · Dec 27, 03:00

**「Context」** Antigravity is Google's AI application development platform, and this announcement extends its capabilities by adding managed cloud deployment. The feature integrates with Google Cloud services including Cloud Run for containerized application hosting, Firestore for database storage, and Google sign-in for authentication.

**「Developer Impact」** Software engineers and AI application developers can now prototype and publish applications without manually setting up cloud infrastructure, reducing the deployment barrier significantly. Developers using eligible Google AI Pro or Ultra accounts should verify their account tier to confirm free deployment eligibility and the 10-application limit before relying on this for production workloads.

**Tags**: `#Google Antigravity`, `#云端部署`, `#AI应用开发`, `#Google Cloud`, `#开发者工具`

---

<a id="item-tech-news-14"></a>
### [Zhiyuan's AGIBOT to launch humanoid robot NORA as 'world's first embodied idol'](https://www.bilibili.com/video/BV1jr2jzGE1B/) ⭐️ 7.0/10

Zhiyuan Robotics \(AGIBOT\), the company founded by engineer Zhihui Jun, has announced that it will launch a highly humanoid advanced intelligent robot named NORA on December 29 at 14:30, positioning it as the world's first 

telegram · zaihuapd · Dec 27, 12:18

**「Background」** Zhiyuan Robotics, known as AGIBOT, is a Chinese robotics company founded by well-known engineer and content creator Zhihui Jun. The company has been developing humanoid and embodied-intelligence robots, and NORA is positioned as a highly anthropomorphic advanced intelligent robot. The launch event will be livestreamed simultaneously on AGIBOT's WeChat Channels, Bilibili, and Xiaohongshu accounts.

<details><summary>References</summary>
<ul>
<li>智元机器人 12 月 29 日首发超拟人智能机器人 NORA，号称“全球首个具身偶像”_新浪科技_新浪网</li>
<li>机器人也要出道了！智元首发超拟人NORA：号称全球首个具身偶像_互动_产品_台灵犀</li>
<li>智元机器人 12 月 29 日首发超拟人智能机器人 NORA，号称“全球首个具身偶像” - IT之家</li>

</ul>
</details>

**Tags**: `#embodied AI`, `#humanoid robotics`, `#product launch`, `#artificial intelligence`, `#technology industry`

---

<a id="item-tech-news-15"></a>
### [Google DeepMind deploys cryptanalysis safeguards for Gemini Carbon and Neon](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) ⭐️ 7.0/10

Google DeepMind has begun deploying dedicated cryptanalysis safeguards for its latest Gemini models, Carbon and Neon, and is updating generative-AI usage policies to prohibit requests that could weaken widely used encryption. The safeguards are expected to affect only a small fraction of requests, with post-quantum migration, security review, teaching, and mathematical proof generation remaining permitted. DeepMind acknowledged that the safeguards may produce false refusals and said it is refining them to reduce false positives.

telegram · zaihuapd · Dec 27, 16:20

**「Context」** Cryptanalysis safeguards are model-level restrictions designed to prevent AI systems from assisting with attacks that could undermine widely deployed encryption. The deployment follows a December 2 call by U.S. agencies urging accelerated migration to post-quantum encryption, a transition that DeepMind says remains supported under the new safeguards.

**「Developer impact」** Developers can continue using Gemini for post-quantum code migration, security review, teaching, and mathematical proof generation, but requests that could weaken widely used encryption will be restricted. DeepMind expects false refusals to occur and is working to reduce them, meaning developers may need to rephrase or retry certain cryptography-related requests.

<details><summary>References</summary>
<ul>
<li>Dedicated cryptanalysis safeguards for Gemini — Google DeepMind</li>
<li>Google adding &#x27;cryptanalysis safeguards&#x27; to Gemini Neon ...</li>
<li>Gemini Carbon and Neon Now Block Cryptanalysis Help: Post-Quantum Migration Stays Allowed, but False Refusals Are Expected - DEV Community</li>

</ul>
</details>

**Tags**: `#AI safety`, `#cryptography`, `#Gemini`, `#security policy`, `#post-quantum encryption`

---

## Financial News

<a id="item-finance-news-1"></a>
### [China's industrial profits rise 14.8% in first 11 months of 2026](https://www.peopleapp.com/column/30053859878-500007847075) ⭐️ 8.0/10

China's industrial enterprises posted a 14.8% year-over-year profit increase for January through November 2026, with total profits reaching 7.45 trillion yuan \(about $1.12 trillion\), according to National Bureau of Statistics data released December 27. Electronic-equipment manufacturers saw profits surge 103.1%.

telegram · zaihuapd · Dec 27, 04:27

**「Background」** The National Bureau of Statistics attributed the profit growth to sustained demand for AI-related equipment, and reported that November's monthly profit rose 4.9% year over year.

**Tags**: `#China industrial profits`, `#electronic equipment`, `#artificial intelligence`, `#economic data`, `#official statistics`

---
{% endraw %}
