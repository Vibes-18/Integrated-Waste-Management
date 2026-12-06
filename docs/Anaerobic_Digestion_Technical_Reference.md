# Anaerobic Digestion & Biogas Production
## A Complete Technical Reference

*Prepared for the Kushalnagar SWM programme — pre-consultation briefing*
*Version 1.0 · July 2026*

---

## How to use this document

This is written to take you from "I know biogas comes from rotting food" to being able to sit opposite a vendor or a process engineer and ask questions that reveal whether they know what they're doing. Sections 1–2 are the science. Sections 3–5 are the physical plant. Sections 6–9 are operations, failure, and commissioning. Section 10 is your vendor interrogation checklist.

Where a number needs verification against a current standard or a lab test on *your* actual waste, it is flagged **[VERIFY]**. Do not carry those into a tender document without checking.

---

# PART I — THE SCIENCE

## 1. The Four-Stage Biochemistry

Anaerobic digestion is not one process. It is four distinct microbial communities working in sequence, each depending on the output of the one before and — critically — each with wildly different growth rates. Almost every operational failure in a digester traces back to this mismatch.

```
COMPLEX ORGANIC MATTER
(carbohydrates, proteins, lipids)
         │
         │  ① HYDROLYSIS          (bacteria, extracellular enzymes)
         ▼
SOLUBLE MONOMERS
(sugars, amino acids, LCFAs, glycerol)
         │
         │  ② ACIDOGENESIS        (fermentative bacteria — FAST)
         ▼
VOLATILE FATTY ACIDS + alcohols + H₂ + CO₂ + NH₃ + H₂S
(acetate, propionate, butyrate, valerate, lactate)
         │
         │  ③ ACETOGENESIS        (syntrophic bacteria — FRAGILE)
         ▼
ACETATE + H₂ + CO₂
         │
         │  ④ METHANOGENESIS      (archaea — SLOW)
         ▼
    CH₄ + CO₂   ("biogas")
```

### 1.1 Stage One — Hydrolysis

Large insoluble polymers cannot cross a bacterial cell wall. They must first be cut into soluble fragments outside the cell, by enzymes the bacteria excrete into the surrounding liquid.

| Polymer | Enzyme | Product |
|---|---|---|
| Cellulose, starch, hemicellulose | Cellulase, amylase, hemicellulase | Glucose, xylose, other sugars |
| Proteins | Protease | Amino acids, peptides |
| Fats, oils, grease | Lipase | Long-chain fatty acids (LCFA) + glycerol |

**Organisms:** *Clostridium*, *Bacteroides*, *Bacillus*, *Cellulomonas*, *Micrococcus*, *Butyrivibrio*.

**Why this matters operationally:**

- For fibrous, lignocellulosic material (garden waste, straw, coffee husk, cattle dung), **hydrolysis is the rate-limiting step of the whole process.** Everything downstream waits on it.
- For soft food waste, hydrolysis is fast and the bottleneck lies further down the chain.
- **Lignin is essentially not degraded under anaerobic conditions.** It also physically shields the cellulose bound to it. This is why woody material, coconut shell, and heavily lignified matter contribute mass and volume to a digester but almost no gas. Any vendor promising good yields from woody waste is either using pre-treatment you haven't been told about, or is wrong.
- Hydrolysis rate follows roughly first-order kinetics; the rate constant depends strongly on **particle size** and **temperature**. This is the entire justification for the shredder in your RFP's BOQ.

**Pre-treatment to accelerate hydrolysis** (options a vendor may propose):
- Mechanical: shredding, maceration, ball milling
- Thermal: 70–90 °C pasteurisation; or thermal hydrolysis at 150–170 °C under pressure (expensive, usually sewage sludge)
- Chemical: alkali (NaOH), acid dosing
- Biological: enzyme dosing, microaeration
- Ultrasonic, microwave (largely research-scale at municipal level)

### 1.2 Stage Two — Acidogenesis (Fermentation)

Soluble monomers are taken into the cell and fermented into short-chain organic acids, alcohols, hydrogen and carbon dioxide.

**Products:** acetic acid (acetate), propionic, butyric, valeric, lactic acids; ethanol; H₂; CO₂; ammonia (from amino acid deamination); hydrogen sulphide (from sulphur-containing amino acids).

**Organisms:** *Clostridium*, *Lactobacillus*, *Streptococcus*, *Escherichia*, *Pseudomonas*, *Bacillus*, *Desulfovibrio*.

**The single most important fact in this document:**

> Acidogenic bacteria grow roughly **10 to 30 times faster** than methanogenic archaea. Acidogens can double in hours. Methanogens take days to weeks.

When you overfeed a digester, the acid-formers immediately convert the new material into VFAs. The methanogens cannot accelerate to match. VFAs accumulate, pH falls, and the falling pH further inhibits the already-struggling methanogens. This is a **runaway feedback loop** called souring or acidification, and it is the single most common way municipal digesters are killed. Recovery takes weeks to months, and sometimes requires complete re-inoculation.

**Everything in the control philosophy of a digester exists to prevent this one thing.**

### 1.3 Stage Three — Acetogenesis (the fragile link)

VFAs longer than acetate (propionate, butyrate, valerate) and alcohols must be converted to acetate before methanogens can use them. This is done by **obligate hydrogen-producing acetogens (OHPA)** — *Syntrophomonas*, *Syntrophobacter*, *Syntrophus*.

Here is the subtlety that separates people who understand digesters from people who don't:

**These reactions are thermodynamically impossible under standard conditions.** Propionate → acetate + CO₂ + H₂ has a positive Gibbs free energy. It only proceeds if the hydrogen produced is removed continuously, keeping H₂ partial pressure below roughly **10⁻⁴ atmospheres**.

The only organisms that remove hydrogen fast enough are the hydrogenotrophic methanogens. So acetogens and methanogens must live in intimate physical proximity, exchanging hydrogen across gaps of micrometres. This is called **syntrophy** or **interspecies hydrogen transfer**.

**Consequences you will actually see:**

- If methanogens are inhibited for *any* reason (ammonia, temperature shock, toxicity), hydrogen builds up, acetogenesis stalls, and **propionate accumulates**.
- **Propionate is the canary.** Rising propionate, and a propionate:acetate ratio above roughly 1.4, is the earliest reliable warning of instability — often visible days before gas output drops or pH moves.
- Excessive mixing physically shears apart the syntrophic microbial aggregates that make this hydrogen transfer possible. **Violent continuous stirring reduces performance.** Gentle or intermittent mixing usually outperforms aggressive mixing.

A parallel pathway, **homoacetogenesis** (4H₂ + 2CO₂ → acetate), is carried out by *Acetobacterium* and *Clostridium aceticum*, competing with hydrogenotrophic methanogens for hydrogen.

### 1.4 Stage Four — Methanogenesis

Performed by **archaea**, not bacteria — a genuinely distinct domain of life. Strictly anaerobic (killed by oxygen exposure), slow-growing (doubling time 3–30 days), and sensitive to nearly everything.

**Three pathways:**

| Pathway | Reaction | Share of CH₄ | Key genera |
|---|---|---|---|
| **Acetoclastic** | CH₃COOH → CH₄ + CO₂ | ~65–70% | *Methanosarcina*, *Methanosaeta* (*Methanothrix*) |
| **Hydrogenotrophic** | 4H₂ + CO₂ → CH₄ + 2H₂O | ~30% | *Methanobacterium*, *Methanoculleus*, *Methanobrevibacter* |
| **Methylotrophic** | Methanol, methylamines → CH₄ | Minor | *Methanosarcina*, *Methanomassiliicoccus* |

**The two acetoclastic genera behave very differently, and knowing this is genuinely useful:**

- ***Methanosaeta*** — high affinity for acetate, thrives at *low* acetate concentrations, grows slowly, forms filaments. Dominant in stable, well-run, lightly loaded digesters. Sensitive to ammonia and shock.
- ***Methanosarcina*** — lower affinity, needs *higher* acetate, but grows faster and is far more robust to ammonia, salt, and pH swings. Forms protective cell aggregates.

A digester that runs at higher loading and ammonia tends to shift toward *Methanosarcina* dominance. This is often a *good* adaptation — it is more resilient. Vendors who talk about "acclimating" a digester to high-ammonia food waste are usually describing this shift, whether or not they name it.

### 1.5 The competing pathway: sulphate reduction

Sulphate-reducing bacteria (*Desulfovibrio*, *Desulfobacter*) consume the same hydrogen and acetate that methanogens need, and are thermodynamically better at it. Where sulphate or sulphur-rich protein is present:

- Methane yield falls
- **H₂S is produced** — corrosive, toxic, and the source of odour complaints
- COD:SO₄²⁻ ratio below ~10 favours sulphate reducers

This is directly relevant if your feedstock includes slaughterhouse waste, certain industrial effluents, or high-protein material.

---

## 2. Process Parameters — The Operating Envelope

This section is the heart of the document. If you memorise one part, memorise this.

### 2.1 Temperature

| Regime | Range | Optimum | Typical HRT | Character |
|---|---|---|---|---|
| Psychrophilic | 10–20 °C | ~18 °C | 60–100+ d | Very slow; unheated rural plants |
| **Mesophilic** | 30–40 °C | **35–37 °C** | 20–30 d | Stable, forgiving, most common |
| Thermophilic | 50–60 °C | **55 °C** | 12–20 d | Faster, better pathogen kill, less stable |

**Critical points:**

- **Rate of change matters more than absolute value.** A digester held steadily at 33 °C will outperform one oscillating between 35 and 39 °C. Tolerance: roughly ±2–3 °C/day mesophilic, ±0.5–1 °C/day thermophilic.
- Thermophilic operation gives faster kinetics and better sanitisation, but **free ammonia toxicity increases sharply with temperature**, and the microbial community is less diverse and therefore less resilient. For a first municipal plant with variable feedstock, **mesophilic is almost always the right call.**
- Kushalnagar's climate (roughly 20–30 °C ambient) means a mesophilic digester needs modest but non-zero heating. Ask vendors for the **heat balance** — how much of the produced gas is consumed heating the digester. In a well-insulated Indian mesophilic plant this should be small; if a vendor's design consumes 15–20%+ of gas output on heating, the insulation or heat exchanger design is poor.

### 2.2 pH

| Zone | Range | Note |
|---|---|---|
| Hydrolysis / acidogenesis optimum | 5.5–6.5 | Acid-formers tolerate low pH |
| **Overall digester optimum** | **6.8–7.2** | |
| Methanogen tolerance | 6.5–8.0 | Sharp inhibition below 6.5 |

pH is a **lagging indicator**. By the time pH has fallen, VFAs have already accumulated substantially and the buffering capacity is exhausted. Never use pH as your primary control parameter. Use FOS/TAC (below).

### 2.3 Alkalinity and the FOS/TAC ratio — your most important daily number

Alkalinity is the digester's chemical shock absorber — mostly bicarbonate, generated from protein degradation and CO₂ dissolution. It neutralises VFAs before they can drop pH.

- **Total alkalinity (TAC):** target **3,000–5,000+ mg/L as CaCO₃** for food waste
- **FOS** (*flüchtige organische Säuren*): volatile organic acids

The **FOS/TAC ratio** (German Nordmann two-point titration method) is the standard operational health metric worldwide:

| FOS/TAC | Interpretation | Action |
|---|---|---|
| < 0.20 | Underfed — capacity being wasted | Increase loading cautiously |
| **0.20 – 0.40** | **Optimal operating band** | Hold |
| 0.40 – 0.50 | Early overload | Stop increasing; watch daily |
| 0.50 – 0.60 | Overloaded | Reduce OLR 25–50% |
| > 0.60 | Acidification underway | Stop feeding; dose alkalinity |

This test costs almost nothing (burette, two reagents, 10 minutes) and should be done **daily or at minimum three times weekly**. If a vendor's O&M plan doesn't include it, that tells you something.

**Alkalinity supplementation** during upset: sodium bicarbonate (preferred — fast, doesn't spike pH), lime/Ca(OH)₂ (cheap but can cause scaling and CO₂ stripping), soda ash.

### 2.4 Volatile Fatty Acids

| Parameter | Stable | Warning | Critical |
|---|---|---|---|
| Total VFA (as acetic) | < 2,000 mg/L | 2,000–4,000 | > 4,000 |
| Propionate | < 500 mg/L | 500–1,000 | > 1,000 |
| Propionate : acetate | < 1.0 | 1.0–1.4 | > 1.4 |

Full VFA **speciation** by gas chromatography is the diagnostic gold standard — it tells you *which* step has stalled. Monthly is usually adequate; during an upset, weekly.

### 2.5 Ammonia — the food-waste killer

Protein degradation releases ammonia. Total ammonia nitrogen (TAN) exists in equilibrium:

**NH₄⁺ (ammonium — relatively benign) ⇌ NH₃ (free ammonia — highly toxic) + H⁺**

The equilibrium shifts toward toxic free ammonia (FAN) as **pH rises** and as **temperature rises**. This creates a vicious circle: ammonia raises pH → more free ammonia → more inhibition.

| Parameter | Inhibition threshold |
|---|---|
| TAN | 1,700–4,000 mg/L (acclimation-dependent) |
| **Free ammonia (NH₃)** | **150–200 mg/L** |

*Methanosaeta* is far more ammonia-sensitive than *Methanosarcina*. Well-acclimated *Methanosarcina*-dominant systems tolerate considerably more.

**Mitigation:** co-digest with carbon-rich, low-nitrogen material; dilute; strip ammonia; recirculate less digestate liquor; drop pH slightly; lower temperature.

**Relevant to Kushalnagar:** Indian food waste is often protein-rich and ammonia risk is real. Coffee husk and garden waste are locally available high-carbon co-substrates.

### 2.6 C:N ratio

| C:N | Effect |
|---|---|
| < 15 | Nitrogen excess → **ammonia inhibition** |
| **20–30** | **Optimal** |
| > 35 | Nitrogen limitation → slow microbial growth |

Typical values **[VERIFY against lab analysis of your actual waste]**:

| Feedstock | Approx. C:N |
|---|---|
| Food/kitchen waste | 15–20 |
| Vegetable market waste | 20–30 |
| Cattle dung | 20–25 |
| Garden/leaf waste | 40–80 |
| Coffee husk / pulp | 25–40 |
| Straw | 60–100 |
| Slaughterhouse waste | 4–10 |

Blending to land inside 20–30 is a core design decision, and the reason co-digestion usually outperforms mono-digestion.

### 2.7 Organic Loading Rate (OLR)

**OLR = kg volatile solids fed per m³ of digester volume per day**

| System | Typical OLR (kg VS/m³/d) |
|---|---|
| Wet CSTR, food waste, mesophilic | 2.0–4.0 (up to 6 well-run) |
| Wet CSTR, thermophilic | 3.0–6.0 |
| Dry / high-solids digestion | 5–12 |
| UASB (soluble waste) | 10–20 |

OLR is the primary control lever and the primary cause of failure. **Overloading is the #1 killer.**

### 2.8 Retention time — HRT vs SRT

- **HRT (hydraulic retention time)** = reactor volume ÷ daily feed volume. How long the *liquid* stays.
- **SRT (solids retention time)** = how long the *microbial biomass* stays.

**SRT must exceed the methanogen doubling time**, or you wash the archaea out faster than they reproduce and the digester fails regardless of how well everything else is set up.

- In a **CSTR**, HRT = SRT (they are coupled). This forces long HRTs — typically **20–30 days** for mesophilic food waste, 25–40 in conservative Indian designs.
- In **UASB / fixed-film / granular** systems, biomass is physically retained, so SRT >> HRT. This allows very short HRT and small reactors — but only works for soluble, low-solids feedstock. **Not applicable to raw food waste.**

### 2.9 Solids

- **TS (total solids):** wet digestion < 15%; semi-dry 15–20%; dry > 20%
- **VS (volatile solids):** the biodegradable fraction. VS/TS ≈ 80–90% for clean food waste; falls sharply with grit and inert contamination.
- **VS destruction:** 50–70% typical for food waste — this is your process efficiency metric.

### 2.10 BMP — Biochemical Methane Potential

**This is the single most important lab test you can commission before finalising plant capacity.**

BMP is a batch assay (30–60 days) that measures the actual methane yield of *your* waste, expressed as **m³ CH₄ per tonne VS**.

| Feedstock | Typical BMP (m³ CH₄/t VS) |
|---|---|
| Food/kitchen waste | 400–550 |
| Vegetable market waste | 300–400 |
| Cattle dung | 150–250 |
| Coffee pulp | 250–350 **[VERIFY — varies widely]** |
| Garden waste | 100–200 |

**Do not accept a vendor's capacity guarantee that is not anchored to a BMP test on Kushalnagar's actual waste.** Yield claims based on generic literature values are the most common source of overpromised plants.

The theoretical maximum can be computed from elemental composition via the **Buswell equation**, but real yields run 60–80% of theoretical because of non-biodegradable fractions and biomass synthesis.

### 2.11 Trace elements — the most-overlooked parameter

Methanogenic enzymes require metal cofactors. **Nickel** sits at the core of cofactor F430 in methyl-CoM reductase — the enzyme that makes the final methane bond. **Cobalt** is central to corrinoids (vitamin B₁₂ analogues). Others: Fe, Mo, Se, W, Zn, Mn.

**Food-waste mono-digestion is very frequently trace-element deficient.** The classic signature is:

> Chronic propionate accumulation and depressed gas yield in a digester where temperature, pH, OLR and HRT all look correct.

Routine dosing of a trace-element supplement is standard practice in European food-waste plants and is cheap. Ask any vendor whether their O&M includes it. Many Indian vendors do not, and it is a common reason plants underperform their nameplate without any obvious fault.

### 2.12 Inhibitors — summary table

| Inhibitor | Threshold | Source | Mitigation |
|---|---|---|---|
| Free ammonia (NH₃) | 150–200 mg/L | Protein | Co-digest high-C, dilute, lower pH/temp |
| H₂S (aqueous) | > 200 mg/L | Sulphur, sulphate | Fe dosing, micro-aeration |
| LCFA | 200–500 mg/L | Fats, oils, grease | Limit FOG, adapt slowly |
| Na⁺ | > 5–8 g/L | Salt in food waste | Dilute |
| K⁺, Ca²⁺, Mg²⁺ | > 3–8 g/L | — | Dilute |
| Heavy metals (Cu, Zn, Cr, Ni) | Varies | Contamination | Source control |
| Antibiotics, disinfectants | Trace | Hospital/dairy waste | Exclude |
| Oxygen | Any sustained ingress | Leaks | Leak repair |

**On fats (FOG):** high-fat feedstock has *excellent* methane potential — roughly twice that of carbohydrate — but LCFAs adsorb onto microbial cell surfaces, cause sludge flotation and foaming, and inhibit at modest concentrations. Fat is a tempting but dangerous co-substrate; introduce slowly and cap the fraction.

---

# PART II — THE PHYSICAL PLANT

## 3. The Process Train, Unit by Unit

This follows the same order as the BOQ in your RFP, so you can read the two side by side.

### 3.1 Reception, weighing, and record-keeping

- **Weighbridge** (vehicle-scale) and/or platform scale. Your RFP specifies a 1–100 kg ISI-approved scale — adequate for sampling, **not** for daily mass balance at 5–10 TPD. For a municipal plant you want vehicle weighing.
- **Tipping floor / receiving bunker**, enclosed, ideally under slight negative pressure with air drawn to a biofilter.
- Every load logged: source, mass, visual contamination grade. Without this you cannot do a mass balance, cannot enforce supply contracts, and cannot diagnose yield problems.

### 3.2 Secondary segregation

Even "source-segregated" waste arrives with plastics, cutlery, glass, ceramic, textiles, sanitary waste.

- Manual **sorting table** (SS, as your RFP specifies), usually a slow-moving belt with pickers on both sides
- **Magnetic separator** for ferrous
- Screens / trommel for grit
- De-packaging units where packaged food is expected

**Why this matters more than it appears:** inert contamination (a) consumes reactor volume that you paid for, (b) settles as grit and progressively reduces effective digester volume — a slow strangulation that shows up years later as declining capacity, (c) destroys pumps and mixers, and (d) **fails your digestate for FCO compliance**, which destroys your manure revenue line. Plastic fragments in compost are the most common reason municipal digestate becomes unsellable.

### 3.3 Size reduction

- **Shredder / hammer mill / macerator.** Target particle size **10–20 mm**.
- Smaller particles = more surface area = faster hydrolysis. Diminishing returns below ~10 mm against rising energy and wear costs.
- Wear parts (hammers, screens, knives) are a major consumable; ask for wear-part cost per tonne over 5 years.

### 3.4 Slurry preparation

Food waste at 20–30% TS must be diluted to **8–12% TS** for a wet CSTR.

**Dilution water source is a significant design decision:**

| Option | Effect |
|---|---|
| Fresh water | Simple; high water demand; dilutes alkalinity and inoculum |
| **Recirculated digestate liquor** | **Preferred** — cuts water demand sharply, returns alkalinity, ammonium, inoculum and trace elements |

Recirculation is close to free performance and water savings — but it also **recirculates ammonia**, so over-recirculation drives ammonia inhibition. Ask vendors what recirculation ratio they design for and what ammonia level it produces at steady state.

Also at this stage: **grit/heavy fraction removal** (sand, glass, bone settle out) and often a **pulper**.

### 3.5 Hydrolysis / pre-acidification tank

Your RFP specifies an SS 304 hydrolysis tank. Retention typically **1–3 days**. Functions:

- Begins hydrolysis and acidification in a vessel where low pH is acceptable
- **Buffers shock loads** — smooths out a bad delivery before it reaches the digester
- Equalises temperature
- Allows pH adjustment before the sensitive main reactor

This is genuinely valuable and a sign of a considered design.

### 3.6 Feeding system

- **Progressive cavity / screw pumps** (your RFP names Heliflow/Alpha class) — handle viscous, fibrous slurry
- Duty + standby configuration (your BOQ notes 1W+1S — good practice)

**Feeding frequency is one of the cheapest performance levers available.** Semi-continuous feeding in many small doses through the day, rather than one or two large dumps, dramatically reduces VFA spikes and improves stability. Automated feeding on a timer is a low-cost, high-value specification.

### 3.7 The digester

**Reactor types:**

| Type | Description | Suits |
|---|---|---|
| **CSTR** | Continuously stirred tank; HRT=SRT | **Food waste — the default choice** |
| Plug flow | Horizontal, minimal mixing, higher TS | Fibrous, dung |
| UASB / EGSB / IC | Granular sludge blanket, biomass retained | Soluble industrial effluent |
| Fixed-film / anaerobic filter | Biomass on media | Low-solids streams |
| Dry batch / garage (Dranco, Kompogas, Valorga) | 20–40% TS, percolate recirculation | Mixed MSW organics, garden waste |
| Two-stage / two-phase | Hydrolysis and methanogenesis separated | High-rate, better control, more complex |
| Covered lagoon | Low-cost, low-rate | Warm climates, dilute waste |
| Fixed-dome / floating drum (Deenbandhu, KVIC) | Small rural | Household to ~1 m³ — **not** municipal scale |

**For 5–10 TPD municipal food waste, a mesophilic wet CSTR is the standard, proven answer.** Be sceptical of exotic proposals unless there is a clear reason.

**Construction:**
- MS with FRP or epoxy internal coating (your RFP's specification — correct, given H₂S corrosion)
- Alternatives: SS 304/316, RCC with lining, GRP, enamelled steel bolted tanks
- **Insulation** and heating: internal coils, external jacket, or external heat exchanger
- **Agitation:** submersible mixer, top-entry paddle, gas recirculation, or hydraulic pump recirculation. Typical energy **5–10 W/m³**. Intermittent mixing schedules often outperform continuous.

**Mandatory safety fittings on the vessel:**
- Pressure relief valve **and** vacuum relief valve (your RFP names PRV; confirm vacuum protection too — **a digester can be collapsed by vacuum during rapid gas draw-off or cooling**, and this is a real and expensive failure)
- Level indication, overflow
- Foam detection / antifoam dosing point
- Sampling ports at multiple depths
- Inspection manhole, with confined-space entry procedure

### 3.8 Gas train

Raw biogas leaves the digester **saturated with water, containing H₂S, and at low pressure**. It must be conditioned before use.

**Typical raw biogas composition from food waste:**

| Component | Range |
|---|---|
| CH₄ (methane) | 55–65% |
| CO₂ | 35–45% |
| H₂S | 100–3,000 ppm (up to 10,000 with sulphur-rich feed) |
| N₂ | < 2% (higher indicates air ingress) |
| O₂ | < 0.5% (**higher = leak = safety issue**) |
| H₂O | Saturated |
| NH₃, siloxanes | Trace |

**Conditioning steps in order:**

**(a) Condensate / moisture removal** — Your RFP specifies an MS tank with SS baffles using ambient cooling. Gas cools, water drops out. Requires **sloped piping and drain traps at low points** — a very common design oversight. Water pooling in gas lines causes flow restriction, pressure fluctuation and freezing/corrosion issues.

**(b) H₂S removal** — Essential. H₂S forms sulphuric acid in the presence of condensate, destroying engines, pipework and burners.

| Method | Notes |
|---|---|
| **Iron oxide / iron sponge** (Fe₂O₃, iron filings) | Your RFP's approach. Simple, cheap, regenerable a limited number of times; media replacement is a recurring cost |
| **Activated carbon** (often impregnated) | Also in your RFP. Effective polishing; consumable |
| **Biological desulphurisation** | Micro-aeration (2–6% air into headspace) lets *Thiobacillus* oxidise H₂S to elemental sulphur. Very cheap OPEX; requires careful air dosing — **too much air is an explosion risk** |
| In-digester iron dosing (FeCl₂/FeCl₃) | Precipitates sulphide as FeS inside the reactor. Simple, effective, cheap |
| Water / chemical (NaOH) scrubbing | Higher capex/opex |

**Targets:** < 200–500 ppm for burners/cooking; < 200 ppm for engines (often < 100 preferred); **< 5 ppm for CBG upgrading**.

**(c) Gas storage** — Double-membrane balloon/dome or separate gasholder. Provides buffer between production (continuous) and consumption (intermittent). **Size it against actual demand profile** — a kitchen that cooks in two peaks needs more storage than a continuously running boiler. Typical 4–12 hours of production.

**(d) Compression** — Your RFP specifies delivery at **2–2.5 bar** to the cooking point. Modest compression, straightforward.

**(e) Flare** — Your RFP specifies an automated electronically-ignited flare. **This is not optional.** It is required for:
- Safe disposal of excess gas when demand is low
- Commissioning and upset conditions
- Preventing methane venting (methane's global warming potential is ~28–34× CO₂ over 100 years — venting destroys your carbon credentials entirely)

**(f) Safety devices** — flame arrestor, non-return valve, PRV, isolation valves, drain traps, fixed gas detection.

### 3.9 Measurement and analysis

- **Gas flow meter** — thermal mass, ultrasonic (your RFP's options), vortex, or diaphragm. Must tolerate wet, corrosive gas.
- **Gas analyser** — CH₄ and CO₂ by infrared; H₂S and O₂ by electrochemical cell. Your RFP correctly requires all four.
- Electrochemical cells have a **finite life (typically 1–2 years)** and drift; budget for replacement and calibration gas. Ask vendors to quote this.

### 3.10 Utilisation pathways

| Route | Conversion | Notes |
|---|---|---|
| **Direct thermal / cooking** | ~21–24 MJ/m³ | Your RFP's route. Simplest, highest overall efficiency |
| CHP / genset | ~1.8–2.2 kWh electrical per m³ | 35–40% electrical efficiency; waste heat runs the digester |
| Boiler / steam | ~85–90% thermal | |
| **Upgrading to CBG** | Water scrubbing, PSA, membrane, amine | To > 90–97% CH₄, then 250 bar compression, PESO licensing. **Large capex step** |

**A practical detail on cooking use:** biogas has a much lower Wobbe index than LPG. **LPG burners will not work correctly on biogas** — they need larger injector orifices and re-set air ratios. Confirm the vendor supplies purpose-built biogas burners (your RFP asks for 4–6 burners) and that pipeline sizing accounts for the low volumetric energy density over the 250–400 m run.

### 3.11 Digestate handling — the half of the plant everyone forgets

Roughly **85–95% of input mass leaves as digestate.** It is not a nuisance, it is a product — and if handled badly, it is a liability that can shut the plant.

**Separation:**
- Screw press (simple, robust, ~20–25% TS solid output)
- Decanter centrifuge (better separation, higher capex/opex)
- Belt press, rotary screen

**Solid fraction (~20–30% TS):** fibrous, needs curing/composting for 2–4 weeks to stabilise and sanitise before sale as soil conditioner.

**Liquid fraction:** nutrient-rich, nitrogen largely as **ammonium — immediately plant-available**, which makes it a genuinely good liquid fertiliser. Options: recirculate to slurry prep, apply to land, or treat.

**Storage:** Your RFP specifies a ~3 m³ MS-FRP slurry tank. **For a 10 TPD plant this is drastically undersized.** A 10 TPD plant produces roughly 8–9 m³/day of liquid digestate. Agricultural demand is seasonal — you cannot sell liquid fertiliser during monsoon or off-season. Standard European practice is **3–6 months of storage**. At minimum, plan several weeks. *This is one of the most important scaling questions to put to your vendors, and a very common cause of Indian plants being forced to shut down or discharge illegally.*

**FCO compliance:** Your RFP requires the manure to comply with Fertiliser Control Order norms. India regulates digestate-derived product as **Fermented Organic Manure (FOM)** / Phosphate-Rich Organic Manure (PROM) under FCO schedules, with limits on moisture, organic carbon, C:N, NPK, heavy metals and pathogens. **[VERIFY current FCO schedule values — they have been amended several times and I would not rely on remembered figures for a tender document.]** Have this checked against the latest gazette notification before it goes into a contract.

### 3.12 Control, instrumentation and data

Your RFP specifies an IP65 automation panel with MCU, modem and 10-inch HMI, plus a real-time health dashboard. Sensible. Ensure it logs and trends:

- Digester temperature (multiple depths), pH, pressure, level
- Gas flow (cumulative + rate), CH₄/CO₂/H₂S/O₂
- Feed mass and timing per batch
- Motor run hours, alarms

**Recommended laboratory schedule:**

| Frequency | Tests |
|---|---|
| **Daily** | Gas volume, gas composition, digester temp, feed mass, visual check |
| **Daily–3×/week** | **FOS/TAC**, pH |
| **Weekly** | TS, VS (feed and digestate) |
| **Monthly** | VFA speciation (GC), TAN/ammonia, digestate NPK |
| **Quarterly** | Trace elements, heavy metals, VS destruction audit |
| **Annually / as required** | BMP re-test, pathogen testing, FCO certification |

### 3.13 Safety — non-negotiables

| Hazard | Detail |
|---|---|
| **Explosion** | Methane LEL **5%**, UEL **15%** in air. Any gas-air mixture in this window plus ignition = explosion |
| **H₂S toxicity** | Detectable by smell at ppb; **olfactory paralysis above ~100 ppm** — you stop smelling it right before it becomes lethal. 700+ ppm causes rapid collapse. Has killed operators in confined spaces in India |
| **Asphyxiation** | CO₂-rich, oxygen-deficient atmospheres in tanks and pits |
| **Confined space** | Digester/tank entry requires permit, atmosphere testing, forced ventilation, harness, standby person |

**Required engineering and administrative controls:** hazardous-area (ATEX/zone) classification, flameproof electricals in zones, fixed CH₄ and H₂S detection with alarms, earthing and bonding, lightning protection, flame arrestors, emergency shutdown, no-smoking/hot-work permit system, operator training, and clear signage. **Fire NOC under NBC 2016** and, where high-pressure storage is involved, **PESO licensing**.

---

# PART III — OPERATIONS

## 4. Commissioning and Start-Up

This is where plants are most often damaged, and where your RFP's D0+90 "Testing, Trial Runs & Inoculation" milestone sits.

**Sequence:**

1. **Mechanical completion, then leak testing** — pressure/soap test of every gas joint. Do not skip.
2. **Air purge** — the headspace is full of air. Filling with methane creates an explosive mixture as it passes through the 5–15% window. Purge with CO₂ or N₂, or fill with water/slurry to displace air. **This is the single most dangerous moment in a plant's life.**
3. **Inoculation** — seed with active anaerobic sludge, typically **20–30% of reactor volume**. Best source is a working digester on similar feedstock; alternative is fresh cattle dung slurry. Quality of inoculum sets your start-up timeline.
4. **Warm-up** — bring to mesophilic temperature slowly, roughly **1 °C/day**.
5. **Staged loading** — start at **25–30% of design OLR**. Increase by 10–15% **only when** FOS/TAC is stable in band, gas output is proportional and CH₄ is holding. If any parameter drifts, hold or step back. Do not increase on a calendar; increase on data.
6. **Steady state** — typically **4–12 weeks**. Methane content should climb from ~40–45% early to a stable 55–65%.

**Performance guarantee testing.** Your RFP defines commissioning success as: treating the stated daily tonnage, FCO-compliant manure, and efficient gas generation. Tighten this before signing:

> Specify a **continuous demonstration period** (30 days is typical), at **full design load**, with **measured** minimum gas yield (m³/tonne of feed at a defined VS), minimum CH₄ %, maximum H₂S, VS destruction %, and third-party lab certification of digestate. "Efficient biogas generation" is unenforceable as written.

## 5. Troubleshooting Matrix

| Symptom | Likely cause | Confirmation | Action |
|---|---|---|---|
| Gas ↓, VFA ↑, pH ↓, FOS/TAC > 0.5 | **Organic overload** | FOS/TAC, VFA | Cut/stop feed; dose bicarbonate; resume at 50% |
| Propionate ↑ with normal temp/pH/OLR | **Trace element deficiency** | VFA speciation; trace metal assay | Dose Fe/Ni/Co/Se supplement |
| Gas ↓, ammonia > 3,000 mg/L | **Ammonia inhibition** | TAN + calculated FAN | Co-digest high-C; dilute; reduce recirculation |
| Foaming, sludge flotation | Overload, FOG/LCFA, surfactants, filamentous growth | Visual, feed audit | Antifoam; cut FOG; reduce OLR; adjust mixing |
| Thick surface crust | Poor mixing; fibrous/plastic material | Visual | Improve mixing schedule; better pre-screening |
| Falling effective volume over years | **Grit accumulation** | Level vs. throughput audit | Desludge; fix grit removal |
| H₂S spike | Sulphate/protein-rich feed | Gas analyser | In-digester Fe dosing; check scrubber media |
| CH₄ % falling, CO₂ rising | Acidification, or hydrolysis outpacing methanogenesis | Gas analyser + FOS/TAC | Reduce OLR |
| **O₂ or N₂ detected in biogas** | **Air ingress — leak** | Gas analyser | **Treat as safety emergency; find and fix leak** |
| Gas production stops abruptly | Toxicity slug (disinfectant, chemical), temp failure | Feed audit, temp log | Identify source; may need re-inoculation |
| Erratic pressure, flow surging | Condensate in gas line | Visual, drain traps | Drain; correct pipe slope |

## 6. Mass and Energy Balance — Worked Example

Do this arithmetic yourself for every capacity a vendor proposes. It takes five minutes and immediately exposes optimistic claims.

**Method:**

```
1. Feed mass (t/d)
2. × TS%                    → tonnes total solids
3. × VS/TS                  → tonnes volatile solids
4. × BMP (m³ CH₄/t VS)      → m³ methane/day
5. ÷ CH₄ fraction           → m³ biogas/day
6. × capture efficiency     → m³ delivered/day
7. × 21.5 MJ/m³             → energy/day
```

**Worked at 5 TPD** (using mid-range assumptions — replace with your lab data):

| Step | Value |
|---|---|
| Feed | 5,000 kg/d |
| TS @ 22% | 1,100 kg TS |
| VS @ 85% of TS | 935 kg VS |
| BMP @ 450 m³ CH₄/t VS | 421 m³ CH₄/d |
| Biogas @ 60% CH₄ | 701 m³/d |
| Delivered @ 90% capture | **~630 m³/d** |
| Energy @ 21.5 MJ/m³ | ~13,500 MJ/d |
| **LPG equivalent** | **~270–290 kg/d** (≈14–15 commercial cylinders) |
| Electricity if genset (~1.9 kWh/m³) | ~1,200 kWh/d (~50 kW continuous) |
| Solid manure | ~0.5 t/d |
| Liquid digestate | ~4–4.5 m³/d |

**Sensitivity — this is the point of the exercise.** Yield per tonne of *fresh* waste ranges roughly **80–150 m³ biogas/t** depending on TS, VS and contamination. Indian municipal food waste tends toward the **lower** end (wetter, more inert contamination) than European literature values. A vendor quoting 150 m³/t on unanalysed Kushalnagar waste is quoting a best case, not a design case.

## 7. Regulatory and Standards Framework (India)

| Instrument | Relevance |
|---|---|
| **SWM Rules 2016** | Mandates processing of segregated wet waste; the legal driver |
| **CPCB guidelines** | Technical norms for waste processing facilities |
| **KSPCB CTE / CTO** | Consent to Establish / Operate — mandatory before construction and operation |
| **MNRE National Bioenergy Programme** | Capital subsidy for biogas/WtE |
| **SATAT** | CBG offtake guarantee and central financial assistance |
| **GOBARdhan** | Rural/urban organic waste-to-energy support |
| **Fertiliser Control Order (FCO)** | Governs sale of digestate as FOM/PROM **[VERIFY current schedule]** |
| **PESO** | Licensing for high-pressure gas storage (CBG route) |
| **NBC 2016 Part 4 / Fire NOC** | Fire safety |
| **OSH Code 2020** | Occupational safety, worker welfare |
| **IS 16087** | Specification for compressed biogas (CBG) **[VERIFY applicability]** |

---

# PART IV — YOUR VENDOR CHECKLIST

## 8. Questions to Put to Every Bidder

**On feedstock and yield**
1. What BMP value are you designing to, and was it measured on *our* waste? If not, will you fund a BMP test before finalising capacity?
2. What TS, VS and contamination level does your guarantee assume? What happens contractually if actual waste differs?
3. What is the designed C:N ratio, and what co-substrate blend achieves it?

**On the reactor**
4. Reactor type, working volume, headspace volume, and design HRT/SRT?
5. Design OLR in kg VS/m³/day — and what is the maximum before instability?
6. Mixing type, power input (W/m³), and schedule (continuous or intermittent — and why)?
7. Heating system, insulation specification, and **what fraction of produced gas is consumed heating the digester**?

**On stability and control**
8. Is FOS/TAC part of the daily O&M routine? Who does it, with what equipment?
9. Does the O&M scope include trace-element dosing? If not, why not?
10. What is the ammonia level at design steady state, given your digestate recirculation ratio?
11. Is feeding semi-continuous and automated, or manual batch?

**On the gas train**
12. Guaranteed H₂S at the point of use, and by which removal method?
13. Scrubber media consumption and replacement cost per year?
14. Gas storage capacity in hours of production — and against what consumption profile?
15. Are the burners purpose-built for biogas (not modified LPG)? Pipeline sizing calculation for the 250–400 m run?

**On digestate — press hard here**
16. Daily volume of solid and liquid digestate at design load?
17. **What storage volume is provided, and how many days does that represent?**
18. Who is the offtaker for the liquid fraction, and what is the monsoon/off-season plan?
19. Will you certify FCO compliance, and who bears the cost if it fails?

**On performance guarantee**
20. Will you accept a 30-day continuous demonstration at full load, with measured minimum m³/tonne, CH₄ %, H₂S, and VS destruction as the acceptance criteria?
21. What are the liquidated damages if guaranteed yield is not met?

**On O&M and lifecycle**
22. Full annual OPEX: manpower (how many, what skill), power (kWh/day), water (m³/day), consumables, media, spares.
23. Comprehensive vs non-comprehensive AMC pricing (your RFP asks for both — insist on it).
24. Spare parts availability guarantee (your RFP asks 10 years) and price list.
25. **Reference sites: three operating plants on food waste at similar scale, and permission to visit unannounced.** Ask specifically for a plant commissioned 3+ years ago — commissioning is easy, sustained operation is the test.

## 9. The Ten Things Most Likely to Go Wrong

Ranked by how often they sink municipal plants in India:

1. **Feedstock shortfall** — plant sized for waste that never arrives. Contract supply before fixing capacity.
2. **Contamination in "segregated" waste** — destroys equipment and digestate saleability.
3. **Overloading during ramp-up** — impatience during commissioning sours the digester.
4. **No gas offtaker** — gas produced with nobody to burn it, so it is flared or vented and the economics collapse.
5. **Digestate with nowhere to go** — undersized storage, no offtake, seasonal demand.
6. **Trace element deficiency** — chronic underperformance nobody diagnoses.
7. **Operator capability** — plant handed to staff without training or lab skills; FOS/TAC never measured.
8. **H₂S neglect** — scrubber media not replaced; corrosion destroys engine/burners.
9. **No spares, no AMC discipline** — one failed pump idles the plant for months.
10. **Grit accumulation** — effective volume silently declines over years.

Bengaluru is the cautionary case in your own state: eleven bio-methanation plants, none functional for seven years, and thirteen small bio-CNG plants that failed. In nearly every case the technology worked and the *system around it* did not.

---

## 10. Glossary

| Term | Meaning |
|---|---|
| **AD** | Anaerobic digestion |
| **BMP** | Biochemical methane potential — m³ CH₄ per tonne VS |
| **CBG** | Compressed biogas (upgraded, ~97% CH₄, 250 bar) |
| **CSTR** | Continuously stirred tank reactor |
| **FAN / TAN** | Free ammonia nitrogen / total ammonia nitrogen |
| **FOG** | Fats, oils and grease |
| **FOM** | Fermented organic manure (FCO category) |
| **FOS/TAC** | Volatile acids to alkalinity ratio — key stability index |
| **HRT / SRT** | Hydraulic / solids retention time |
| **LCFA** | Long-chain fatty acids |
| **LEL / UEL** | Lower / upper explosive limit |
| **OLR** | Organic loading rate (kg VS/m³/day) |
| **OHPA** | Obligate hydrogen-producing acetogens |
| **PROM** | Phosphate-rich organic manure |
| **TS / VS** | Total solids / volatile solids |
| **UASB** | Upflow anaerobic sludge blanket |
| **VFA** | Volatile fatty acids |
| **Wobbe index** | Measure of gas interchangeability in burners |

---

*Figures marked **[VERIFY]** — and all FCO, IS and statutory values — should be confirmed against current gazette notifications and against laboratory analysis of Kushalnagar's actual waste before entering any tender or contract document.*
