
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
Answer: Google is a leading global technology company under Alphabet Inc., founded in 1998, known for its dominant search engine, extensive advertising ecosystem, major AI investments (notably Gemini), and a broad portfolio spanning cloud computing, software, hardware, and consumer services. Google’s search engine remains its core product, driving massive global usage and forming the backbone of its advertising business. Google Ads and YouTube Ads continue to evolve with AI-driven formate and automation.
---

## 2) Case A — Data‑centre operator: <Google>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)
- Answer: energy: Google signed agrement for over 12 GW of net new clean energy in 2025, thye largest total annual in the history.
- operational emission: Despite in 37% electricity demand, operational emmision fall by 2% in 2025.
- scope 3 emissions:It increase by25% to 11.57milliones tones.
- water stwership: Google achieved a water replishment gap of 78% while consumption grew by 34%
- AI impact: The ai acceleration growth to the data centres.

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.* 
Location based: Location-based emissions refers to what you physically consume at your operations site or business facility. It’s calculated using solely the average emission intensity of the local grid where you source power. 
market based:Unlike location-based methods, the calculation for market-based emissions focuses on the individual company and its contract agreements in the market. Market-based emissions are associated with energy a company purchases, which is different from the power the local grid generates. 

Risk and trade 
Answer: Google is using high electricty and growing Ai centers everywhere. 

---

## 3) Case B — Digital platform: <tiktok>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*
Answer: TikTok’s parent company ByteDance reports clear climate commitments: a 2030 target for operational carbon neutrality, a planned 90% reduction in operational emissions from a 2021 baseline, and 100% renewable electricity across global operations by 2030. TikTok itself has launched carbon‑removal partnerships and renewable‑energy data‑center initiatives, though detailed Scope 1–3 emissions disclosures remain limited.
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*
Answer: TikTok’s dominant workloads are high‑bitrate video streaming and continuous AI inference for its recommendation engine. A realistic way to cut load‑based emissions without harming user experience is to time‑shift non‑urgent AI/batch analytics to cleaner grid hours, since these jobs do not affect real‑time video delivery or recommendations.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*
Answer:TikTok’s water footprint comes almost entirely from its data‑center operations: cooling high‑density video‑streaming and AI‑inference servers and the water used indirectly through electricity generation. ByteDance does not disclose official water data, but independent estimates suggest extremely high consumption driven by TikTok’s video‑heavy architecture
---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*
- Answer: Reducing the environmental footprint of AI and cloud services without harming performance.
-  expanding beyond current carbon‑aware scheduling.  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*
- Answer:  This increases the likelihood of seeing similar content in your feed.
- limiting the time spend on tiktok can significantly lower the carbon emissins.

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
