# Self-Powered Decay Heat Removal for Nuclear Spent Fuel Pools

**A Feasibility Assessment of the SP-DHRS Triad Architecture for Indefinite Passive Cooling Under Extreme Grid Failure Scenarios, with Fleet-Wide Retrofit Analysis**

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Status: First Draft](https://img.shields.io/badge/Status-First_Draft-orange)
![Version: 1.0b](https://img.shields.io/badge/Version-1.0b-blue)

**Document ID:** AG-2026-0209-8432  
**Date:** 09 February 2026  
**Author:** Aaron Garcia — Independent Researcher ([aaron@garcia.ltd](mailto:aaron@garcia.ltd))

---

## Abstract

No country currently mandates passive cooling for nuclear spent fuel pools (SFPs). The U.S. nuclear fleet stores approximately 86,000 metric tonnes of spent fuel at 75 sites across 33 states, all dependent on active cooling systems vulnerable to prolonged grid failure. High-altitude electromagnetic pulse (EMP) and Carrington-class geomagnetic disturbance (GMD) events can simultaneously disable the electrical grid for months to years — far exceeding the coping assumptions of current regulatory frameworks such as FLEX and 10 CFR 50.155. Large power transformer replacement lead times have extended to 128–210 weeks (2.5–4 years), transforming what was once a days-long recovery problem into a potential multi-year blackout scenario.

This paper presents the **SP-DHRS Triad**, a three-subsystem passive architecture that exploits the central insight that decay heat is simultaneously the hazard requiring mitigation and the energy source available to drive that mitigation. The Triad integrates: **(A)** Giffard-type steam injectors for emergency water inventory makeup, **(B)** saddle-loop ammonia thermosyphons for primary heat rejection via roof-mounted air-cooled condensers, and **(C)** Fluidyne liquid-piston Stirling pumps for pool destratification and mixing. The system contains zero semiconductors, requires zero electrical power, zero human intervention, and zero external logistics. It activates automatically through staged thermal triggers (wax-motor actuators and shape memory alloy springs) and self-regulates in proportion to cooling demand via inherent negative feedback.

A fleet-wide geometric and structural analysis confirms that all 94 operating U.S. reactors — spanning BWR Mark I/II/III and PWR designs from Westinghouse, Combustion Engineering, and Babcock & Wilcox — possess the vertical clearance (8–15 m minimum) and structural characteristics required for saddle-loop thermosyphon retrofit. The saddle loop routes evaporator piping over the pool wall rather than through it, eliminating underwater penetrations and enabling installation without draining the pool or compromising liner integrity. The estimated fleet-wide retrofit cost of $5–14 billion represents 4–11% of the NRC's own estimate for the consequences of a single spent fuel pool fire event ($125 billion), and under 1% of independent estimates ($2 trillion).

This paper is a speculative framework and feasibility study. It does not include CFD simulations, finite element seismic analysis, formal probabilistic risk assessment, or coupled transient modelling. It is published as a call for collaboration with nuclear engineers, thermal-hydraulic researchers, regulatory specialists, and materials scientists.

---

## Keywords

`nuclear safety` · `spent fuel pool` · `passive cooling` · `decay heat removal` · `thermosyphon` · `natural circulation` · `steam injector` · `Fluidyne` · `Stirling pump` · `station blackout` · `electromagnetic pulse` · `geomagnetic disturbance` · `Carrington event` · `FLEX` · `defence-in-depth` · `autarkic safety system` · `EMP` · `GMD` · `retrofit` · `NRC` · `IAEA` · `saddle loop` · `ammonia heat pipe` · `spent fuel pool fire`

---

## Summary of Findings

| Finding | Detail |
|---|---|
| **Threat** | EMP and Carrington-class GMD can cause multi-year grid failure, exceeding all current SBO coping assumptions |
| **Core Insight** | Decay heat is both the hazard and the energy source for its own mitigation |
| **Proposed Solution** | SP-DHRS Triad: steam injectors + ammonia thermosyphons + Fluidyne pumps |
| **Fleet Compatibility** | 94/94 (100%) operating U.S. reactors geometrically and structurally compatible |
| **Key Innovation** | Saddle loop design — zero pool penetrations, installable without draining |
| **Fleet-Wide Cost** | $5–14 billion (4–11% of single-event consequence estimate) |
| **Regulatory Precedent** | Post-Fukushima HCVS orders (EA-13-109) provide tested mandate pathway |
| **Additional Candidates** | ~15–20 decommissioning sites with wet storage (110+ total facilities) |

---

## Document Structure

1. **Introduction** — The unaddressed safety gap and scope
2. **The Dual Threat Environment** — EMP and GMD characterisation, grid recovery timelines
3. **Decay Heat: The Threat and the Resource** — Physics, time-to-boil analysis, conceptual inversion
4. **Existing Passive Safety Precedents** — AP1000, ESBWR, Chinese PSFS programme, FLEX
5. **Technology Assessment** — Thermosyphons, steam injectors, and Fluidyne pumps
6. **The SP-DHRS Triad Architecture** — Integrated three-subsystem design
7. **Resolving the Cold Start Paradox** — Staged activation sequence
8. **Operational Sequence: 30-Day Blackout** — Phase-by-phase scenario walkthrough
9. **Fleet-Wide Retrofit Feasibility Analysis** — All 94 U.S. reactors assessed by type
10. **Engineering Retrofit Considerations** — Seismic, materials, licensing, FMEA
11. **Regulatory Framework and Compliance** — NRC, IAEA, and the case for autarkic safety
12. **Discussion and Limitations** — Technical uncertainties, scaling, cost analysis
13. **Conclusion and Recommendations** — Phased regulatory action plan

---

## Key References

### Standards and Regulatory Documents

- **ANSI/ANS-5.1-2014 (R2019)** — Decay heat power in light water reactors
- **10 CFR 50.63** — Loss of all alternating current power (Station Blackout Rule)
- **10 CFR 50.155** — Mitigation of beyond-design-basis events
- **10 CFR 50.109** — Backfitting
- **NRC PRM-50-96** — Petition for rulemaking on passive SFP cooling (denied May 2025)
- **NRC EA-12-049** — Order for mitigation strategies (FLEX)
- **NRC EA-13-109** — Order for hardened containment venting systems (HCVS)
- **NUREG-1738** — Technical study of SFP accident risk at decommissioning plants
- **NUREG-2161** — Consequence study of a beyond-design-basis SFP event at a Mark I BWR
- **NUREG/CR-3069** — Interaction of electromagnetic pulse with commercial nuclear plant systems (Sandia, 1983)
- **IAEA SSR-2/1 Rev. 1** — Safety of nuclear power plants: design requirements
- **IAEA-TECDOC-626** — Safety-related terms for advanced nuclear plants
- **INSAG-10** — Defence in depth in nuclear safety

### Key Technical Literature

- **Fu, W. et al. (2015)** — "Investigation of a long term passive cooling system using two-phase thermosyphon loops for the nuclear spent fuel pool." *Annals of Nuclear Energy*, 85, 346–356.
- **Han Xu et al. (2024)** — Five-year experimental validation of separated plate heat pipe configuration for Linglong One (ACP100). *Progress in Nuclear Energy*.
- **Kwidzinski, R. (2019)** — Low-pressure steam injector operation at 62–130 kPa. IMP-PAN, Poland.
- **Dumaz, P. et al. (2005)** — DEEPSSI project: PWR emergency feedwater via steam injectors. *Nuclear Engineering and Design*.
- **West, C.D. (1987)** — "Liquid Piston Stirling Engines." ORNL/TM-10475, Oak Ridge National Laboratory.
- **Mazhar, A.R. et al. (2024)** — Review of liquid-piston Stirling engines: low-cost, simple, maintenance-free.
- **Riley, P. (2012)** — "On the probability of occurrence of extreme space weather events." *Space Weather*, 10(2).
- **Riley, P. & Love, J.J. (2017)** — Extreme geomagnetic storms: probability re-assessment.
- **Moriña, D. et al. (2019)** — Carrington-class event probability via Weibull counting process. *Scientific Reports*.
- **Von Hippel, F., Schoeppner, M. & Lyman, E. (2016–2017)** — SFP fire consequence re-evaluation. *Science & Global Security*.

### Design Precedents

- **Westinghouse AP1000** — Passive Residual Heat Removal (PRHR) and Passive Containment Cooling System (PCS)
- **GE-Hitachi ESBWR** — Isolation Condenser System (ICS), 100% natural circulation
- **China Nuclear Power Engineering (CNPE)** — PSFS programme, CAP1400 thermosyphon validation

---

## Intended Audience

This paper is addressed to:

- Nuclear safety regulators (NRC, IAEA, ONR)
- Reactor and spent fuel pool engineers
- Thermal-hydraulic researchers
- Materials scientists
- Seismic qualification engineers
- Nuclear policy analysts

---

## Methodology and Transparency

This work is grounded in 30 years of multi-sector experience in systems engineering. In the spirit of transparency, generative AI tools (Claude, Google Gemini, and ChatGPT) were utilised as force multipliers for data synthesis and editorial accessibility, including as assistive technology for dyslexia. All citations were manually validated. The intellectual oversight and responsibility for accuracy and originality rest entirely with the author.

---

## Call for Collaboration

This is not a funding request. It is a technical case for a necessary safety improvement and an invitation for collaboration. Every year of delay adds approximately 2,000 metric tonnes of spent fuel to pools dependent on active cooling vulnerable to the very threats this technology was designed to survive.

Contributions, critiques, and collaboration inquiries are welcome at [aaron@garcia.ltd](mailto:aaron@garcia.ltd).

---

## License

This work is dedicated to the public domain under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license. You may copy, modify, distribute, and use the work, even for commercial purposes, without asking permission.

---

## Citation

```
Garcia, A. (2026). Self-Powered Decay Heat Removal for Nuclear Spent Fuel Pools:
A Feasibility Assessment of the SP-DHRS Triad Architecture for Indefinite Passive
Cooling Under Extreme Grid Failure Scenarios, with Fleet-Wide Retrofit Analysis.
AG-2026-0209-8432, v1.0b. https://github.com/[repository-url]
```

```bibtex
@techreport{garcia2026spdhrs,
  title     = {Self-Powered Decay Heat Removal for Nuclear Spent Fuel Pools},
  author    = {Garcia, Aaron},
  year      = {2026},
  month     = {February},
  number    = {AG-2026-0209-8432},
  version   = {1.0b},
  type      = {Feasibility Study},
  note      = {First Draft}
}
```
