# Self-Powered Decay Heat Removal for Nuclear Spent Fuel Pools

**A Feasibility Assessment of the SP-DHRS Triad Architecture for Indefinite Passive Cooling Under Extreme Grid Failure Scenarios, with Fleet-Wide Retrofit Analysis**

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Status: Final Draft](https://img.shields.io/badge/Status-Final_Draft-orange)
![Version: 3.0](https://img.shields.io/badge/Version-3.0-blue)
[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.18558182-blue)](https://doi.org/10.5281/zenodo.18558182)

**Document ID:** AG-2026-0209-8432
**Date:** 09 February 2026 · v3.0 revision: 23 August 2026
**Author:** Aaron Garcia — Independent Researcher ([aaron@garcia.ltd](mailto:aaron@garcia.ltd))

---

## What this is

A speculative feasibility study for **passive, self-powered decay heat removal from nuclear spent fuel pools** during multi-year grid failure (EMP / Carrington-class GMD). The proposed SP-DHRS Triad exploits the fact that decay heat is both the hazard and the available energy source:

* **(A)** Giffard-type steam injectors — emergency water inventory makeup
* **(B)** Saddle-loop ammonia thermosyphons — primary heat rejection via roof-mounted air-cooled condensers, routed *over* the pool wall: zero underwater penetrations, installable without draining
* **(C)** Fluidyne liquid-piston Stirling pumps — pool destratification and mixing

**Honest positioning:** passive heat-pipe SFP cooling is not a new concept — China's CNPE has prototype-validated it at 200 kW scale for Linglong One, and Fu et al. (2015) modelled 1,528 loops removing 16 MW from a CAP1400 pool. The untested additions are the over-the-wall saddle-loop retrofit geometry across the existing US fleet, the three-subsystem triad integration, and the EMP/GMD regulatory argument. Nothing has been built; no CFD, seismic FEA, PRA, or coupled transient modelling has been performed.

## Key claims, honestly tagged

* Decay heat can boil a recently-offloaded pool in as few as 10 hours — standard ANS-5.1 physics [DEMONSTRATED]
* Heat-pipe thermosyphon SFP cooling works at relevant scales in published research and Chinese prototypes [DEMONSTRATED]
* Steam-injector makeup at low pressure works at lab scale; nothing nuclear-qualified exists [PARTIAL]
* Fluidyne pumps reach 1–3 m head against a 12 m requirement — therefore assigned to mixing duty only, not primary pumping [LIMITED]
* All 94 operating US reactors geometrically compatible with saddle-loop retrofit [SCOPING ANALYSIS — testable site-by-site]
* Fleet-wide retrofit cost $5–14 billion vs $125 billion–$2 trillion single-event consequence estimates [SCOPING]

## Status and correspondence

* Submitted to IAEA, NRA (UK), and ORA in February 2026. No responses received as of 23 August 2026.
* NRC denied PRM-50-96 (the petition this paper's regulatory case builds on) on 7 May 2025 — see [Federal Register 2025-07899](https://www.federalregister.gov/documents/2025/05/07/2025-07899/long-term-cooling-and-unattended-water-makeup-of-spent-fuel-pools).
* Openly seeking critique and collaboration from thermal-hydraulic, materials, seismic, and regulatory specialists.

## Version history

| Version | Date | Change |
|---|---|---|
| 3.0 | 2026-08 | Corrected large-power-transformer lead times to 120–210 weeks (Wood Mackenzie, Apr 2024); removed internal editorial metadata debris; filenames aligned to document title |
| Feb 2026 | 2026-02-09 | First public edition ([Zenodo DOI 10.5281/zenodo.18558182](https://doi.org/10.5281/zenodo.18558182)) |

The Zenodo record is being updated to v3.0; GitHub is the canonical artefact.

## Repository contents

* `Self_Powered_Decay_Heat_Removal_Feasibility_Study.pdf` / `.docx` — the full study (27 pp).
* CC0 1.0 public domain licence.

## Contact

Aaron Garcia ([aaron@garcia.ltd](mailto:aaron@garcia.ltd)), Independent Researcher.
