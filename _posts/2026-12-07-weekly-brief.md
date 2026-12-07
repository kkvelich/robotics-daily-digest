---
layout: post
title: "Weekly Robotics Brief — 2026-12-07"
date: 2026-12-07
tags: [funding, humanoids, deployments, foundation-models, china, policy, conferences]
---

# Weekly Robotics Brief — Week of 2026-12-07

## TL;DR

- **China drops a regulatory bomb**: Export controls on legged robots, dexterous hands, and control software take effect December 29 — Xpeng says Iron exports unaffected; broader industry scrambles to audit compliance.
- **Humanoid's HMND 01 goes live at Schaeffler**: First European humanoid production deployment starts at two German plants this month under a robot-as-a-service model.
- **NVIDIA GR00T 2 + Isaac Lab 3.0 land at CoRL**: 95% task-success with 5 demos; open world-action model on Cosmos sets a new training benchmark for the field.
- **Cognex closes $500M RealSense deal**: Intel's depth-sensing spinout absorbed by machine-vision incumbent — a signal Intel's robotics perception play is over.
- **CES 2027 goes all-in on robots**: Agility CEO keynotes the main dinner; 50 k sq ft new robotics floor; Hyundai Mobis previews 27 mobility technologies.

---

## 1. Funding & M&A

| Company | Stage | Amount | Lead | What they build | Compute | Source |
|---|---|---|---|---|---|---|
| Sunrise Robotics (Slovenia) | Series A | $40M | Atomico | Dual-arm factory robotic cells | Undisclosed | [The Robotics Media](https://theroboticsmedia.com/article/sunrise-robotics-raises-40m-series-a-factory-floor-robots) |
| Lumos Robotics (China) | Series A+ | Several hundred M CNY | Undisclosed | Industrial robot skill platforms | Undisclosed | [RoundOS](https://roundos.ai/funding/deals/lumos-robotics-series-a-plus-2026-12-05) (Dec 5) |
| Promise Robotics (Canada) | Series B | CAD $40M (~$28M USD) | White Star Capital | Physical-AI homebuilding robots | Undisclosed | [Evertiq](https://evertiq.com/news/2026-12-07-canadas-promise-robotics-raises-28-million-in-series-b) (Dec 7) |

**M&A:**
- **Rockwell Automation / AGILOX** (definitive agreement, Nov 30): Rockwell acquires Austrian forklift-style AMR maker AGILOX; deal expected to close in fiscal Q2 2027. Pairs AGILOX's European forklift AMRs with Rockwell OTTO flatbed AMRs. Source: [SDCE](https://www.sdcexec.com/warehousing/robotics/news/22979070/rockwell-automation-inc-rockwell-automation-acquires-agilox-for-amr-leadership), [AutomationMag](https://www.automationmag.com/rockwell-automation-signs-definitive-agreement-to-acquire-agilox/)
- **Cognex / RealSense** (closing confirmed this week): $500M all-cash. Intel's depth-sensing spinout — separated from Intel just 17 months ago — joins machine-vision incumbent Cognex. Expected $80–90M revenue in 2026. Strategic implication: Intel's standalone robotics perception bet is effectively over. Source: [The Robot Report](https://www.therobotreport.com/realsense-left-one-big-company-why-is-it-joining-another/), [SEC 8-K](https://www.sec.gov/Archives/edgar/data/0000851205/000085120526000071/exhibit991-pressrelease.htm)

*Context (Nov 12, just outside window)*: Agile Robots raised $500M Series F led by SoftBank + NVIDIA at an $8.5B valuation. Source: [Forbes](https://www.forbes.com/sites/johnkoetsier/2026/11/12/germanys-agile-robots-raises-500-million-from-softbank-nvidia-at-85-billion-valuation/)

---

## 2. Product Launches & Demos

- **Humanoid HMND 01 at Schaeffler (live, Dec 2026)**: Wheeled humanoid begins live deployment at Schaeffler Herzogenaurach (box handling, live production) and Schweinfurt (validation). Bosch is European contract manufacturer; series production line starts Aug 2027. Source: [The Robot Report](https://www.therobotreport.com/humanoid-partners-with-bosch-schaeffler-scale-robot-production/), [News Today World](https://newstodayworld.org/breaking-news/2026/12/03/schaeffler-hmnd-01-humanoid-deployment-begins/) (Dec 3, date via search index)
- **Hyundai Mobis CES 2027 preview** (Dec 3): Teases 27 new mobility technologies including robotics components ahead of CES January debut. No silicon specs disclosed. Source: [WiseVoter](https://wisevoter.com/world/2026/12/03/hyundai-mobis-robotics-ces-2027) (Dec 3, date via search index)
- **Enchanted Tools enters liquidation** (Dec 2): French humanoid startup seeks buyer. Notable as a cautionary data point on European independent humanoid development. Source: [The Robot Report](https://www.therobotreport.com/) (Dec 2)

---

## 3. Foundation Models & Software

**NVIDIA GR00T 2 + Isaac Lab 3.0** (unveiled CoRL, Nov 9–12; code availability targeted Dec 2026):
- GR00T 2 is an open frontier world-action model (WAM) built on NVIDIA Cosmos, trained on 100 k hours of egocentric human data.
- Benchmark: 40/50 tasks without demos, 71% avg success with 1 demo/task, **95% with 5 demos** (NVIDIA-internal benchmark).
- Isaac Lab 3.0: modular physics-engine support (Newton + PhysX), multi-GPU training, agent-driven environment setup. GA reportedly late Oct 2026.
- Source: [The Robot Report](https://www.therobotreport.com/nvidia-launches-gr00t-2-isaac-lab-3-0-corl/), [NVIDIA Blog](https://blogs.nvidia.com/blog/robotics-simulation-advancements-corl/), [CryptoBriefing](https://cryptobriefing.com/nvidia-gr00t-2-isaac-lab-3-corl/)

**Figure Helix 02 VLA** (ongoing, powering Figure 03 at BMW): End-to-end pixels-to-actions policy driving live sequencing logistics at Spartanburg. No new model release this week but deployment context confirms production readiness. Source: [Figure AI](https://www.figure.ai/news/f-03-at-bmw)

*Nothing material on Physical Intelligence, Google RT-X successors, or LeRobot updates this week.*

---

## 4. Customer Deployments

- **Humanoid HMND 01 → Schaeffler** (Herzogenaurach + Schweinfurt, Germany, Dec 2026): Live production box handling (Herzogenaurach) and factory validation (Schweinfurt). RaaS model; 4-digit unit target across global Schaeffler sites by 2032. Source: [Drives & Controls](https://drivesncontrols.com/schaeffler-humanoid-deal-could-deliver-more-than-50000-robots-in-5-years/), [The Robot Report](https://www.therobotreport.com/humanoid-partners-with-bosch-schaeffler-scale-robot-production/)
- **Figure 03 → BMW Spartanburg** (ongoing from June 2026): Logistics sequencing — picking components from unsorted bins into just-in-sequence trolleys for assembly. Helix 02 VLA control. Prior Figure 02 pilot produced >30,000 BMW X3 over 11 months. Source: [BMW Press](https://www.press.bmwgroup.com/global/article/detail/T0458778EN/bmw-group-advances-the-use-of-physical-ai-in-production-with-figure-03-project-in-spartanburg?language=en)
- **Boston Dynamics Stretch**: Crossed 50M autonomously unloaded boxes at commercial customer sites (cumulative milestone confirmed this period). Source: [iiot-world](https://www.iiot-world.com/artificial-intelligence-ml/robotics/physical-ai-deployment-roi-humanoid-robots/)

---

## 5. Competitive Silicon Watch ⚠️

| Chip | Maker | TOPS | Power | Robotics relevance | Intel pressure? |
|---|---|---|---|---|---|
| Jetson Thor | NVIDIA | ~2,000+ | 60–750W | Reference platform for Humanoid, Agility, Figure | **High** — dominates humanoid head compute |
| GR00T N2 / Cosmos | NVIDIA | SW-defined | — | World-model training + inference; GR00T 2 ecosystem lock-in | **High** — full-stack SW moat |
| Hailo-10H | Hailo | 20 TOPS (INT8) / 40 TOPS (INT4) | ~2.5W | Raspberry Pi AI HAT+ 2 adoption; thermally constrained AMRs | Moderate — different tier |
| RB6 | Qualcomm | 70–200 TOPS | 5–15W | 5G-connected AMRs; no new Dec announcement | Moderate |
| Core Ultra S3 | **Intel** | ~180 TOPS (CPU+GPU+NPU combined) | — | Cobots (Sensory AI Ella, Trossen, Oversonic); launched May 2026 | **Defender** |

**Key signal**: NVIDIA's GR00T 2 / Isaac Lab 3.0 / Cosmos stack creates an end-to-end software-defined moat that binds humanoid makers to Jetson Thor. The Cognex/RealSense close removes Intel's strongest robotics perception asset with no announced replacement. Intel's edge-robotics position depends entirely on Core Ultra S3 wins in cobot/AMR OEMs — no new design-win announcements this week.

Sources: [AIM Multiple](https://aimultiple.com/edge-ai-chips), [Edgewisely](https://www.edgewisely.com/top-7-edge-ai-platforms-and-chips-2026/), [Rutronik](https://www.rutronik.com/article/when-robots-learn-to-understand-their-environment-intelr-coretm-ultra-series-3-lays-the-foundation-for-the-next-generation-of-physical-ai), [Intel Newsroom](https://newsroom.intel.com/artificial-intelligence/intel-core-ultra-series-3-for-edge-ai-robotics)

---

## 6. China Robotics Ecosystem

**⚠️ TOP STORY — Legged Robot Export Controls:**
- China Ministry of Commerce + General Administration of Customs announced export controls effective **December 29, 2026** covering: legged robots, wheeled-legged robots, integrated joints, dexterous hands, robot OS, simulation systems, cloud-edge-device platforms, motion control software, and swarm-coordination technology. Licensing required; not an outright ban.
- Xpeng exec (Dec 2): Controls will not affect complete-unit Iron exports; H2 2027 global deliveries on track. ([CnEVPost](https://cnevpost.com/2026/12/02/xpeng-china-legged-robot-export-controls-wont-affect-iron/) — date via search index)
- UBTech: Complete humanoid hardware falls outside control scope; no direct business impact.
- Sources: [People's Daily](https://en.people.cn/n3/2026/1201/c90000-20524730.html), [Dataconomy](https://dataconomy.com/2026/12/01/china-to-impose-export-controls-on-legged-robots-from/), [SCMP](https://www.scmp.com/tech/tech-war/article/3376332/china-imposes-new-robot-export-controls-tech-rivalry-us-intensifies)

**Market & Competitive:**
- AgiBot overtook Unitree in H1 2026 (~8,400 units, 44% global share); Unitree ~5,900. Together ~75% of global humanoid shipments. ([SCMP](https://www.scmp.com/tech/tech-trends/article/3363544/agibot-overtakes-unitree-top-global-humanoid-robot-vendor-first-half-amid-ipo-push))
- Unitree IPO cleared regulatory review on Shanghai Star Market; pricing and registration pending. ([TechTimes](https://www.techtimes.com/articles/317632/20260602/unitree-ipo-cleared-agibot-hits-10000-units-china-humanoid-robot-duopoly-takes-shape.htm))
- Xpeng Iron: Mass production targeted end-2026; first global deliveries H2 2027. ([Gulf News](https://gulfnews.com/technology/meet-iron-made-in-china-humanoid-robot-with-200-degrees-of-freedom-1.1730967157407))
- Lumos Robotics (China) raised Series A+ at ~hundreds of millions CNY for industrial robot skill training. ([RoundOS](https://roundos.ai/funding/deals/lumos-robotics-series-a-plus-2026-12-05))
- Chinese humanoid ethics standard (drafted by UBTech, Unitree, AgiBot): requires consent for intimate contact, bars fostering emotional dependence, mandates one-click emotion-disabling. ([TNW](https://thenextweb.com/news/china-humanoid-robot-ethics-standard-one-click-emotional-switch))

---

## 7. Policy / Standards / Safety

- **China legged-robot export controls** (effective Dec 29): See Section 6. Broadest robotics export-control action globally this year. ([People's Daily](https://en.people.cn/n3/2026/1201/c90000-20524730.html))
- **EU Machinery Regulation**: Takes direct effect **January 20, 2027** — applies to all manufacturers including non-EU. Replaces Machinery Directive 2006/42/EC. Robotics makers have weeks to finalize CE compliance paths. ([Lexology](https://www.lexology.com/library/detail.aspx?g=483dc6ab-2b3e-4865-b919-b2131e218b51))
- **Chinese humanoid ethics standard**: Formal drafting underway; not yet mandatory. ([TNW](https://thenextweb.com/news/china-humanoid-robot-ethics-standard-one-click-emotional-switch))

*Nothing material on ISO 10218 revisions, FDA medical-robot clearances, or NHTSA/OSHA actions this week.*

---

## 8. Conferences & Signals

- **CES 2027** (Jan 6–9, Las Vegas): **Agility Robotics CEO Peggy Johnson keynotes the Leaders in Technology Dinner** (Jan 7, with CNBC's Julia Boorstin). CES adds 50,000 sq ft dedicated robotics + components floor space — a structural signal that robotics has displaced consumer electronics as the show's headline draw. ([CES press release](https://www.ces.tech/press-releases/agility-ceo-peggy-johnson-to-keynote-ces-2027-leaders-in-technology-dinner), [Robotics & Automation News](https://roboticsandautomationnews.com/2026/12/06/agility-robotics-ceo-peggy-johnson-to-keynote-ces-2027-as-robotics-takes-center-stage/108140/) Dec 6)
- **Hyundai Mobis at CES 2027**: 27 new mobility technologies announced Dec 3; robotics components among them. ([WiseVoter](https://wisevoter.com/world/2026/12/03/hyundai-mobis-robotics-ces-2027))
- **CoRL 2026** (Nov 9–12, Austin): NVIDIA GR00T 2 + Isaac Lab 3.0 were the marquee announcements; sets the technical agenda for foundation-model robot training heading into 2027. ([NVIDIA Blog](https://blogs.nvidia.com/blog/robotics-simulation-advancements-corl/))
- **Robotics Summit 2027** (Boston, Jun 2–3): Speaker proposals due Dec 30. ([The Robot Report](https://www.therobotreport.com/robotics-summit-2027-opens-call-for-speakers/))

---

## So What — Strategic Implications

1. **China's export controls are a double-edged sword**: The controls nominally hurt Chinese legged-robot makers' near-term export velocity, but they also signal Beijing's view that this technology is strategically sensitive — meaning the government will pour subsidies in. Expect a surge of domestic scale announcements in Q1 2027 to compensate.

2. **Intel's robotics perception layer is gone**: The Cognex/RealSense close marks the end of Intel's standalone depth-sensing play. With Core Ultra S3's NPU pitch still gaining traction in cobots/AMRs but no perception IP, Intel's differentiation story in edge robotics now rests entirely on the OEM ecosystem and OpenVINO software. The moat is thin against NVIDIA's Jetson + GR00T 2 + Cosmos stack.

3. **GR00T 2 creates platform gravity**: 95% task success with 5 demos is a commercially meaningful number. If code/weights drop in December as planned, humanoid teams will anchor their training pipelines to Isaac Lab — making the Jetson Thor a default choice, not a selection. Watch for OEM commit announcements at CES 2027.

4. **European humanoid deployment is real but fragile**: Humanoid's HMND 01 at Schaeffler is the first confirmed European humanoid production deployment. Juxtaposed with Enchanted Tools' liquidation, it underscores a bifurcation: RaaS models backed by Tier 1 OEMs (Bosch manufacturing, Schaeffler anchor customer) can survive; independent startups without industrial anchors cannot.

5. **Watch next week**: NVIDIA GR00T 2 code/weights public release; CES 2027 pre-announcements accelerating; any formal Chinese licensing decisions under new legged-robot controls; Unitree IPO pricing timeline.

---

*Tags: funding, humanoids, deployments, foundation-models, china, policy, conferences*
