---
layout: post
title: "Weekly Robotics Brief — 2026-11-23"
date: 2026-11-23
tags: [funding, humanoids, foundation-models, china, policy, conferences]
---

# Weekly Robotics Brief — Week of 2026-11-23

## TL;DR

- **Genesis AI raises $500M Series A** (Nov 17) at $3.5B valuation — NVIDIA, AMD, Khosla, T. Rowe Price backing — biggest round of the week for general-purpose humanoid dexterity.
- **MIIT issues 5 humanoid robot national standards** (Nov 16) covering dexterous hands, drive joints, testing, training data — Beijing's standardization push ahead of year-end deployment mandate.
- **X Square Robot releases WALL-OSS-1.0** (Nov 23) — native joint-pretraining VLA, not an adapter on an existing VLM — signals shift in foundation-model architecture philosophy.
- **ROSCon Belgium (Nov 25–26)** is days away; first ROSCon in Belgium, focus on ROS 2 and industrial applications — watch for follow-on community releases.
- **Intel's edge robotics position faces ongoing pressure** with no new Nov announcements vs. NVIDIA's deepening Isaac/Thor ecosystem — OpenVINO Physical AI GA must ship before year-end.

---

## 1. Funding & M&A

| Company | Stage | Amount | Lead Investors | What they build | Compute | Source |
|---|---|---|---|---|---|---|
| Genesis AI | Series A | $500M at $3.5B | Khosla Ventures, Premji Invest, Eclipse | General-purpose Eno humanoid for factory/warehouse; ~30–40 units deployed | Not disclosed | [PRNewswire, Nov 17](https://www.prnewswire.com/news-releases/genesis-ai-raises-500m-series-a-at-3-5b-valuation-to-master-human-level-dexterity-in-general-purpose-robots-and-deploy-at-scale-302941249.html) |

Co-investors: NVIDIA NVentures, AMD Ventures, Samsung Next, Ericsson Ventures. Genesis is piloting Eno with LG CNS (manufacturing/logistics, South Korea). Total raised: $605M. [Forbes, Nov 17](https://www.forbes.com/sites/johnkoetsier/2026/11/17/genesis-ai-raised-500-million-to-create-human-level-robot-hands/)

**Context — just outside 7-day window:** Agility Robotics listed on Nasdaq as $AGLT (Nov 5, ~$465M gross from SPAC); Tutor Intelligence closed $75M Series B led by a16z (Nov 2). Both signal a maturing public-market and institutional appetite for humanoid/AMR plays.

---

## 2. Product launches & demos

*Nothing material confirmed within Nov 16–23.*

**Tracking (unverified):** A humanoid robot release calendar lists a Sanctuary AI RFM-004 commercial launch on Nov 18 in Vancouver — could not confirm via primary source. Discard unless Sanctuary AI newsroom confirms.

---

## 3. Foundation models & software

**X Square Robot — WALL-OSS-1.0** (Nov 23): Native VLA foundation model using joint pretraining of vision, language, and action from scratch rather than adding an action head to a pretrained VLM. Tagline: "Understand More, Act Better." [(Manila Times / GlobeNewswire, Nov 23)](https://www.manilatimes.net/2026/11/23/tmt-newswire/globenewswire/x-square-robot-introduces-wall-oss-10-understand-more-act-better-a-native-foundation-model-for-the-physical-world/2475923)

**Research & Markets 2026 Embodied AI VLA Report** (Nov 16): Names the competitive field as NVIDIA WAM, Alibaba WorldVLA, Tencent Hunyuan 3D World Model, Unitree UnifoLM-WMA-0, and AgiBot GE-1. Key finding: world models are converging toward standard stack; OEM entry is accelerating commercialization. [(GlobeNewswire, Nov 16)](https://www.globenewswire.com/news-release/2026/11/16/3403762/28124/en/2026-Embodied-ai-robot-large-models-and-vision-language-action-vla-research-report-world-models-and-oem-investment-accelerate-commercialization-and-mass-production.html)

**Intrinsic Core** (released at ROSCon Global, Sept 2026 — ongoing adoption): Google's Intrinsic open-sourced its ROS 2-compatible real-time control, motion/grasp planning, pose estimation (atop NVIDIA FoundationPose), and Open Machine Tending reference design under Apache 2.0. Requires ROS 2 Lyrical Luth. Community adoption ramping heading into ROSCon Belgium. [(Unite.ai)](https://unite.ai/intrinsic-open-sources-core-robotics-capabilities-at-roscon-2026/)

---

## 4. Customer deployments

*Nothing material this week.*

**Ongoing context:** Amazon's fleet exceeded 1M robots earlier in 2026; Vulcan dexterous-picking arms active in Spokane + Hamburg with broad 2027 rollout planned. Wetour Robotics secured a $20M multi-site warehouse framework deal (up to 20 sites) in early November.

---

## 5. Competitive silicon watch ⚠️

**No new chip announcements this week.**

| Vendor | Platform | Specs | Robotics Status | Intel pressure? |
|---|---|---|---|---|
| **NVIDIA** | Jetson Thor T3000/T2000 | 2,070 FP4 TFLOPS, 130W | GA July 2026; adopters: Agility, Amazon, Boston Dynamics, Figure | ⚠️ High — mainstream pricing, integrated Isaac stack |
| **Intel** | Core Ultra Series 3 (Panther Lake) | 180 TOPS, hybrid CPU/GPU/NPU | 130+ design engagements; OpenVINO Physical AI Suite v2026.2 (Sept 17 GA) | Defending position |
| **Ambarella** | X7 standalone accelerator | PCIe/USB AI co-processor | Sept 2026 launch; targets retrofit of existing robot controllers | Moderate — retrofit play |
| **Qualcomm** | Dragonwing IQ10 Series | 100 dense TOPS | Physical AI for robotics promoted at CES 2026 | Moderate |

**Intel-pressure assessment:** NVIDIA's Jetson Thor T3000/T2000 (July 2026) at mainstream price points is the primary near-term threat — directly targeting AMRs and cobots where Core Ultra competes. Ambarella X7's retrofit approach threatens Intel in upgrade cycles. OpenVINO Physical AI GA (planned 2H 2026) needs to ship before year-end to close the software story gap.

Sources: [NVIDIA blog, Jul 15](https://blogs.nvidia.com/blog/2026/07/15/jetson-thor-robotics-edge-ai-agent/) · [Intel newsroom](https://newsroom.intel.com/artificial-intelligence/intel-core-ultra-series-3-for-edge-ai-robotics) · [Ambarella X7](https://thedatatechtimes.com/semiconductors/ambarella-launches-x7-standalone-ai-accelerator-edge-co-processing)

---

## 6. China robotics ecosystem

**MIIT — 5 humanoid robot national standards issued (Nov 16):** Standards cover capability assessment, training facilities, training data, integrated electric drive joints, and dexterous hands. Issued alongside 274 broader industry standards covering AI and semiconductors. Signals Beijing accelerating standardization ahead of MIIT/SASAC's Dec 31 deployment mandate (10,000+ humanoid robots commercially deployed by year-end). [(date via search index)](https://humanoid.guide/china-issues-five-humanoid-robot-standards-covering-testing/)

**Production landscape (preceding weeks):**
- **AgiBot:** Led H1 2026 humanoid shipments at 8,600+ units per IDC (43.1% global share per Counterpoint). Preparing reported Hong Kong IPO.
- **XPeng Iron:** Raised $900M+ at $6.3B valuation (Aug). Mass production on track for end-2026; customer deliveries 2027. Overseas sales planned.
- **Unitree:** R1 humanoid from $5,900; leading on price-performance for research/commercial buyers.

**US FCC import ban** (effective July 28, 2026): Bans importation and sale of new foreign-made humanoid and quadruped robots in the US. Chinese OEMs rerouting to Europe, SE Asia, and Middle East. [tocco.earth (date via search index)](https://tocco.earth/article/us-china-humanoid-robot-ban-2026)

**Rare earths:** US-China truce extended to Jan 10, 2027; no permanent replacement. Humanoid robot supply chains exposed to neodymium/dysprosium dependency.

---

## 7. Policy / standards / safety

**MIIT 5 humanoid robot standards (Nov 16):** See China section. Five standards: capability assessment, training facilities, training data, integrated electric drive joints, dexterous hands. Part of a 274-standard package also covering semiconductors, cloud computing, and data security.

**EU Machinery Regulation (EU) 2023/1230:** Replaces the Machinery Directive from Jan 20, 2027 — ~8 weeks away. Robot manufacturers need to finalize compliance. [astor.com.pl](https://www.astor.com.pl/en/articles/safety-standards-in-robotics-new-legal-regulations-coming-into-force-in-2027/)

**EU AI Act:** High-risk AI provisions for regulated products (including robots as AI systems) pushed to Aug 2, 2028 via AI Omnibus. EU Regulation 2026/1744 simplifies implementation. Watch for delegated acts in Q1 2027.

**US FCC foreign robot ban:** See China section. Reshaping global distribution strategies.

---

## 8. Conferences & signals

**ROSCon Belgium — Nov 25–26 (Nivelles, Belgium):** First ROSCon in Belgium. Focus on ROS 2, simulation, industrial applications. With Intrinsic Core (~2 months post-launch) now in community hands, expect real-world adoption reports and new ROS 2 package announcements. [discourse.openrobotics.org](https://discourse.openrobotics.org/t/roscon-belgium-2026/52931)

**ROSCon India — Dec 3 / ROSCon Turkey — Dec 3–4:** Regional ROS events; signal for geographic expansion of ROS 2 industrial adoption.

**IEEE-RAS Humanoids 2026 — Dec 7–9:** 25th International Conference on Humanoid Robots. Workshop on humanoids for space exploration (Dec 7). High-signal event for bipedal locomotion benchmarks and VLA evaluation.

**CES 2027 (Jan):** Next major silicon/edge-AI announcement window. Expected: Intel Panther Lake production updates, Qualcomm Dragonwing refresh, potential NVIDIA robotics platform news.

---

## So what — strategic implications

1. **Genesis AI's $500M validates "dexterity is the bottleneck" thesis.** NVIDIA *and* AMD co-investing in the same round is unusual — signals both compute vendors see manipulation foundation models as the key wedge into industrial deployment. Watch for Eno's compute platform disclosure: if NVIDIA silicon, it widens the Isaac ecosystem lead; if custom/open, it's a neutral signal.

2. **World models going mainstream.** WALL-OSS-1.0 (native joint pretraining) on the same week as the Research & Markets world-model convergence report is a signal, not a coincidence. Teams still using adapter-based VLAs face a generalization gap; expect native-pretraining approaches to dominate 2027 benchmarks.

3. **China's regulatory forcing function tightens.** MIIT's 5 standards + year-end deployment mandate = compliance clock. Chinese OEMs that meet both domestic standards and demonstrate real production deployments by Dec 31 will emerge with certified, production-hardened systems — durable competitive advantage in ROW markets even with the US FCC ban in place.

4. **Intel's Nov silence is strategic risk.** No new Intel announcements this week while NVIDIA's Isaac/Thor ecosystem continues to deepen with software integrations. OpenVINO Physical AI GA must ship before year-end. If it slips to 2027, Intel loses the 2H 2026 design-win window for 2027 product cycles.

5. **Watch ROSCon Belgium (Nov 25–26).** Intrinsic Core's Apache 2.0 release has had ~2 months of community uptake. Belgium will surface real adoption reports from European industrial integrators — a leading indicator for whether Intrinsic (Google) can build a durable open-source position against ROS 2 vanilla and NVIDIA Isaac Lab.
