# Integrated Solid Waste Management — Kushalnagar, Kodagu, Karnataka. 

### Project Status - Defunct

> Interactive decision-support tools, financial models, and technical analysis for a municipal solid-waste-management programme — including dashboards and maps to help visualise waste-related problems in Kodagu.

A portfolio case study of an end-to-end solid-waste-management (SWM) programme developed for **Kushalnagar Town Municipal Council (TMC)**, Kodagu district, Karnataka, porposed as an EPMC engagement. It spans the full arc from waste characterisation and technology selection through financial modelling, feasibility analysis, and stakeholder-facing decision tools. The project is vibe-coded with instructions given at each stage of planning and code execution, as per project requirements and data availability. 

---

## Interactive Dashboards

- **Waste Management Simulator** — toggle interventions (segregation, composting, biogas, recycling, user fees, RDF…) and watch diversion rate, landfill load, CO₂ avoided, and revenue update live:
  `https://vibes-18.github.io/Integrated-Waste-Management/tools/kushalnagar_waste_simulator.html`
- **Financial Model Glossary** — searchable reference for every term in the financial model:
  `https://vibes-18.github.io/Integrated-Waste-Management/docs/SWM_Financial_Model_Glossary.html`
- **Model Logic & Formula Reference** — logic-flow diagrams and formula walkthroughs for the simulator and the financial model:
  `https://vibes-18.github.io/Integrated-Waste-Management/tools/Model_Logic_and_Formula_Reference.html`

*(Use .html links above and open them in the browser)*

## Financial Dashboards (Excel)

- **SWM Financial Model** - `https://github.com/Vibes-18/Integrated-Waste-Management/blob/main/models/Kushalnagar_SWM_Financial_Model.xlsx`
- **Plastic Recycking Model** - `https://github.com/Vibes-18/Integrated-Waste-Management/blob/main/models/Kushalnagar_Plastic_Recycling_Model.xlsx`

---

## The problem

Kushalnagar generates roughly 15 tonnes of municipal waste a day with low source segregation, limited collection coverage, legacy waste in the landfill, and a river (Cauvery) adjacency that makes uncontrolled disposal an environmental and compliance risk. The TMC needed a credible, financeable plan: what to build, at what scale, funded how, and with what environmental and revenue outcomes.

## Approach

- Characterised the waste stream and benchmarked it against SWM Rules 2016 and CPCB norms.
- Compared waste-to-energy and processing technologies using published multi-criteria studies, then pressure-tested each against local conditions (feedstock, scale, skills, offtake).
- Built financial models to size infrastructure, test scenarios, and show cost recovery.
- Packaged the analysis into interactive tools a non-technical council audience could explore.

## What's in here

- **Interactive simulator** — a browser-based decision-support model (vanilla JS + Chart.js): population and composition sliders, eight intervention toggles, scrap-rate inputs, and live KPIs, charts, and a scenario outcome table.
- **Two financial models (Excel)** — an integrated 9-sheet SWM model (revenue build-up, CAPEX/OPEX, 10-year cashflow, NPV/IRR/payback, scenario analysis) and a 7-sheet plastic-recycling model with four capacity scenarios and a live feedstock-adequacy check.
- **Technical analysis** — a feasibility study for plastic recycling (process, polymers, machinery, market, siting) and supporting reference material.
- **Figures** — waste composition, infrastructure gap matrices, and a cross-study technology-comparison used in the programme deck.

## Skills demonstrated

Financial modelling · scenario & sensitivity analysis · data visualisation · feasibility & techno-economic analysis · literature synthesis · front-end tool-building (HTML/JS/Chart.js) · translating technical analysis for non-technical decision-makers.

## My role

Led the analysis and built the models and decision-support tools for the engagement — waste characterisation, technology evaluation, financial modelling, and the interactive simulator — and packaged the outputs for presentation to the municipal council.

---

## Repository contents

```
docs/      SWM_Financial_Model_Glossary.html
models/    Kushalnagar_SWM_Financial_Model.xlsx, Kushalnagar_Plastic_Recycling_Model.xlsx
tools/     kushalnagar_waste_simulator.html, Model_Logic_and_Formula_Reference.html
assets/    waste composition, gap matrices, cross-study comparison (PNG)
```

- The simulator loads Chart.js and fonts from a CDN, so it needs an internet connection to draw its charts. The glossary and logic reference are fully self-contained and work offline.
- The Excel models are formula-driven — edit the **Assumptions** sheet and the rest recalculates.

## Note on data

- Produced under a consulting engagement. **Figures are illustrative / working estimates pending client verification** unless stated otherwise, and are badged as such inside each file (e.g. "PROPOSED ESTIMATE", `[VERIFY]`).
