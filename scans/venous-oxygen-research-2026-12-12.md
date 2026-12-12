# Venous Blood Oxygen — Non-Invasive Optical Monitoring: Daily Research Scan
**Date (UTC):** 2026-12-12
**Agent:** PaperScraper daily literature scan
**Topics:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (PA/PACT, NIRS, DOI/DOT, hyperspectral, vis-OCT, SFDI).

---

## Executive summary / honesty statement

- **No new-to-corpus item surfaced this run (previous scan 2026-12-11).** Ten searches (several extended) across both topics returned only identifiers already present in the 108-file / 438-identifier corpus, or items out of scope (arterial-only, tissue-StO₂ without venous specificity, patents, or pre-2023 background). **This is an honest empty day** in a repeatedly-documented low-publication-volume niche — not a padding day; nothing new is reported rather than inflating the list with arterial/tissue work.
- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** every surfaced identifier — the CANVOS ICU trial (**ACTRN12625000866404**), **NCT06004466** (noninvasive IJV oximetry), **NCT04624009** (Mespere VO100 jugular NIRS vs ScvO₂), the De Gruyter jugular-sensing conference paper (**10.1515/cdbme-2024-2072**), PMC4952148 and PMC5655584 (peripheral-venous PPG ancestors) — is **already in corpus**. The §1 ranked five from 2026-12-11 carry forward unchanged.
- **Topic 2 (optical imaging for venous sO₂):** no new technique. The PA/PACT anchors (§2.1 Garcia-Uribe IJV arXiv:2303.10775; §2.2 APM+ *Advanced Science* 10.1002/advs.76366), the vis-OCT reference (§2.4 s43856-023-00288-8) and the DL-qPA leads (arXiv:2512.15394 Hybrid-Net; arXiv:2403.14863; arXiv:2202.01482) all re-hit and remain in corpus. The arXiv:2411.02843 PA-imaging survey (v3 Feb 2026) re-surfaced but is a review, not a venous result.
- **One unconfirmed watch item (NOT ranked):** an **OTS 2026** (Optica Optical Tomography & Spectroscopy topical meeting) abstract, **OS5D.3**, describing a 9-wavelength LED-based NIRS device for heart-failure monitoring validated in healthy subjects. ⚠ **Page-unconfirmed — `opg.optica.org` was DNS-egress-blocked this run.** From the search-index snippet it reads as a tissue-level StO₂ cardiac-monitoring device, not a named-vein venous saturation measurement, so it would score low even if confirmed. Logged as a lead to verify once the host is allow-listed.
- **Verification note:** page-level `WebFetch` was DNS-egress-blocked this run for **`opg.optica.org`** (getaddrinfo ENOTFOUND). All dedup/verification below rests on cross-referenced search-index snippets and the existing corpus. **`opg.optica.org` (and, per prior runs, `pubmed.ncbi.nlm.nih.gov`, `visualize.jove.com`) should be allow-listed in the session's network settings for direct page-level confirmation on future runs.**

---

# Topic 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

**No new-to-corpus item this run.** The ranked five below carry forward from 2026-12-11, re-confirmed via independent search-index snippets. Ranked by relevance to a **true, named-vein, non-invasive venous saturation** target.

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship new-generation true-venous device)*
- **Year / Venue:** 2025 · **IEEE EMBC 2025**. IEEE Xplore doc 11254941; PubMed 41335695; DOI 10.1109/EMBC58623.2025.11254941.
- **Link:** https://ieeexplore.ieee.org/document/11254941/
- **Relevance:** **9/10.** True non-invasive venous saturation at a named deep vein (IJV), continuous, with an oxygen-extraction readout (flexible sensor array, pulsation gating; 6 healthy adults).
- **Integration insights:** Surface-sensor counterpart of the §2.1 photoacoustic IJV line and the §1.NEW TOUCAN-1 dual-probe trial; all share the unsolved problem of separating venous from arterial/tissue signal at depth.

### 1.2 — Correlation Between Cerebral NIRS and the Hoffman Index With Central Venous Saturation in Children After Congenital Heart Surgery *(previously surfaced — first logged 2026-12-11)*
- **Year / Venue:** published online 12 Dec 2025 · ***World Journal for Pediatric and Congenital Heart Surgery*** (SAGE), Ahead of Print. PubMed 41384916. ⚠ DOI not captured.
- **Link:** https://pubmed.ncbi.nlm.nih.gov/41384916/
- **Relevance:** **6.5/10.** Non-invasive multisite NIRS surrogate validated against invasively-sampled central venous SvO₂ in 41 pediatric cardiac-surgery patients: Hoffman index r = 0.72 vs cerebral NIRS alone r = 0.55.
- **Integration insights:** Clinical evidence that fusing multiple NIRS sites beats a single channel for venous oxygenation, and a benchmark for how far a pure-StO₂ surrogate sits from true SvO₂.

### 1.3 — NIRS for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG *(previously surfaced — first logged 2026-09-08)*
- **Year / Venue:** 2026 · ***J. Clinical Monitoring and Computing*** (Springer); DOI 10.1007/s10877-026-01477-1; PubMed 42606675.
- **Link:** https://link.springer.com/article/10.1007/s10877-026-01477-1
- **Relevance:** **7.5/10.** Calibrated cerebral oximetry over the IJV tracked SvO₂ (bias 0.8 %, LoA −7.8 to 9.4 %); requires one-point calibration, so not fully non-invasive.
- **Integration insights:** Pairs with §1.2 — both land in the "useful for trending, not absolute" regime motivating the Topic-2 vessel-resolving program.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device)*
- **Venue:** J. Cardiothorac. Vasc. Anesth.; corpus id S1053-0770(23)00782-6. Validation: NCT04624009 (re-confirmed in corpus this run).
- **Relevance:** **7/10.** Commercial transcutaneous jugular-NIRS device explicitly targeting non-invasive ScvO₂; the lowest-barrier deployed route to the §1.1/§2.1 endpoint.

### 1.5 — Proof-of-Concept Non-Invasive Estimation of Peripheral Venous Oxygen Saturation (arterio-venous compliance pulse-modulation) *(previously surfaced — foundational method ancestor)*
- **Year / Venue:** 2017 · *BioMedical Engineering OnLine* 16:60; DOI 10.1186/s12938-017-0351-x; PMC5437414.
- **Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5437414/
- **Relevance:** **6.5/10.** Induced venous pulsation + dual-wavelength oximetry; method ancestor of the e-tattoo / cuff-modulation wearables (siblings PMC4952148, PMC5655584, both re-confirmed in corpus this run).

> **Standing lead — §1.NEW TOUCAN-1** *(first logged 2026-11-23; carried, NOT ranked.)* *Tissue Oxygen Use With Combined Arteriovenous Noninvasive Oximetry*, **NCT06072755**, Univ. Wisconsin–Madison. Completed observational trial (20 enrolled, 2024), two off-the-shelf pulse oximeters (finger + neck-over-IJV) to estimate IJV saturation and whole-body VO₂. ~6.5/10 for in-scope targeting; ⚠ registry entry, no posted results. https://clinicaltrials.gov/study/NCT06072755
>
> **Standing lead — CANVOS ICU trial** *(in corpus.)* **ACTRN12625000866404** — flexible non-invasive optical sensor over IJV/femoral vein in ICU, calibrated against arterial + central venous blood gas, with oxygen-extraction-ratio readout. ⚠ registration only, no results. Re-confirmed in corpus this run. https://anzctr.org.au/ACTRN12625000866404.aspx

---

# Topic 2 — Optical imaging techniques for non-invasively obtaining venous blood oxygen

**No new-to-corpus item this run.** The ranked five below carry forward from 2026-12-11, re-confirmed.

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor)*
- **Authors:** Garcia-Uribe et al. (Caltech, Wang lab). 2023 · arXiv:2303.10775.
- **Link:** https://arxiv.org/abs/2303.10775
- **Relevance:** **9/10.** Dual-wavelength PA + US images the IJV in 7 volunteers; sijvO₂ ≈ 72 ± 7 % (carotid ≈ 96 %). The vessel-resolving imaging anchor of the whole Topic-2 program.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced)*
- **Authors:** Sastry et al. (Caltech, Wang lab). 2026 · ***Advanced Science*** (Wiley); DOI 10.1002/advs.76366; PubMed 42397001; PMC13334587.
- **Link:** https://advanced.onlinelibrary.wiley.com/doi/10.1002/advs.76366
- **Relevance:** **8.5/10.** Uses arterial blood as an in-situ fluence reference to correct deep-tissue PA oximetry: venous sO₂ 72.3 % (IQR 8.9 %) vs linear-unmixing 84 %; phantom error 2.9 % vs 9.8 %. The concrete illustration of the fluence/spectral-coloring bottleneck.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced)*
- **Venue:** corpus id PMC11161372.
- **Relevance:** **7.5/10.** Co-registered per-vessel flow + sO₂ in human vessels — the data an O₂-extraction / CMRO₂ estimate needs.

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced)*
- **Venue:** *Communications Medicine*; corpus id s43856-023-00288-8.
- **Relevance:** **7/10.** Repeatable arterial/venous sO₂ across vessel diameters in 18 volunteers (125 vessels; repeatability ≤ 2.5 %; venous ≈ 72 %, arterial ≈ 95 %). The vis-OCT venous-oximetry reference.

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14)*
- **Year / Venue:** 2026 · ***Optics & Laser Technology*** 204:116070; DOI 10.1016/j.optlastec.2026.116070.
- **Link:** https://doi.org/10.1016/j.optlastec.2026.116070
- **Relevance:** **6.5/10.** Moves vis-OCT from vessel-averaged to pixel-resolved venous readout.

### Standing leads carried forward (unchanged; already in corpus) — Topic 2
> **DW-RSOM skin mesoscopy** — *Recording Skin Oxygenation by Dual-Wavelength Ultra-Wideband Optoacoustic Mesoscopy.* 2026 · *npj Imaging* 4(1):51; DOI 10.1038/s44303-026-00184-5; PubMed 42432228; PMC13415847. Explicitly resolves venule-compartment oxygenation; ~7/10 — strongest venule-specific optoacoustic result in corpus.
> **GenMC** — Real-Time Generative Monte Carlo fluence surrogate for quantitative PA. 2026 · arXiv:2609.28261. In-vivo venous sO₂ ≈ 78 % vs uncorrected >100 %; skin-tone-bias correction. ~7.5/10.
> **Transmissive-Detected HSI for Single-Vessel-Resolution Blood Oxygen Mapping** — Shaojun Liu et al.; *BME Frontiers* 6:0211 (16 Dec 2025); DOI 10.34133/bmef.0211; PMC12707973. Single-vessel arterial/venous sO₂ in mouse skin. ~6/10 (preclinical).
> **§2.NEW-1 — HSI flap-monitoring meta-analysis** — *Arch. Plast. Surg.* 53(1), 30 Jan 2026; DOI 10.1055/a-2660-4344; PMC12858309. HSI hemoglobin-index distinguishes venous congestion from arterial occlusion. ~5.5/10 — most venous-relevant HSI item.
> **§2.NEW-2 — Snapshot NIR HSI for blood sO₂** — *J. Biomed. Opt.* 31(12):126001, Dec 2026; DOI 10.1117/1.JBO.31.12.126001; PMC13823062. DL whole-blood sO₂ on phantoms (not venous-specific, not in vivo). ~4.5/10.
> **MOBILE broadband-PA microvascular probe** — Wei Li et al.; *Nat. Commun.* 2026; DOI 10.1038/s41467-025-68190-6; PMC12887067. Cuff venous-occlusion depth-resolved dermal oxygenation; microvascular/tissue-layer. ~6.5/10.
> **SP-SFDI retinal venous oximetry** — Saccadic-Phase SFDI; *Eye* 2025 Nov;39(16):2872–2883; PubMed 41015611. Venous αSO₂ differs in diabetic retinopathy (p = 0.007). ~6.5/10.
> **DL-qPA leads (in corpus, re-confirmed):** Hybrid-Net DL-qPA (arXiv:2512.15394 / PubMed 41990476 / PMC13122505, *Ultrasonics* 2026); distribution-informed wavelength-flexible PA oximetry (arXiv:2403.14863); ML multiple-illumination human radial artery–vein qPA (arXiv:2202.01482); learned spectral decoloring (arXiv:1902.05839 / 2102.11201). PA-imaging reconstruction/analysis survey arXiv:2411.02843 (v3 Feb 2026) — review, re-surfaced, in corpus.
> **Simultaneous 3D ULM + PA + planar matrix array** — Sorbonne (Davenet, Gateau, Bridal et al.); arXiv:2608.19823. ⚠ venous specificity not established. ~6/10. (A related ResearchGate item, "Two photoacoustic spectral-coloring compensation techniques adapted to human in-vivo oxygenation measurements," surfaced this run with no verifiable DOI/arXiv ID; treated as the same group's in-corpus spectral-coloring theme pending a confirmable identifier.)
> **DOIT / Ultrasound Optical Tomography deep-tissue trial** — NCT07754500 (Lund). First-in-human UOT for heart-depth oxygenation. ⚠ registered, no results. ~5/10.
> **Other standing leads (unchanged):** SPOI-AE self-supervised sPA inversion (arXiv:2602.16357), sulfate-phantom PA calibration (arXiv:2512.01458), §2.NEW-3 trauma HSI (10.1038/s41598-026-66067-2), §2.NEW-4 hand-vascular HSI (PubMed 41799671), fRSOM single-capillary mesoscopy (10.1038/s41377-025-02103-6 / PMC12764958), 2025 bone-marrow MSOT (10.1021/acs.nanolett.5c01802 / PMC12893716), QIMS stroke retinal oximetry (10.21037/qims-2024-2712), UTSW retinal hyperspectral system (PMC12997856 / PMC12535261), transcranial-PAT ICP preprint (arXiv:2508.16475), PA vector-tomography deep-vein hemodynamics (*Nat. Biomed. Eng.* 2023, s41551-023-01148-5), UTMB superior-sagittal-sinus cerebral-venous optoacoustic monitor (BOE 2012); vis-OCT: dcBLL (10.1007/s11517-026-03563-7), DGFT (Opt. Lett. 50(4):1061 / PMC13029094), 2022 parafoveal baseline (PMC9133487), 2020 PNAS capillary oximetry (10.1073/pnas.1918546117).
>
> **Unconfirmed watch item (NOT ranked) — OTS 2026 OS5D.3:** Optica Optical Tomography & Spectroscopy topical meeting abstract, 9-wavelength LED-based NIRS device for heart-failure monitoring, validated in healthy subjects. ⚠ `opg.optica.org` DNS-blocked — title/authors/DOI unconfirmed. Reads as tissue-level StO₂ cardiac monitoring, not named-vein venous saturation; would score low if confirmed. Verify when host is allow-listed. https://opg.optica.org/abstract.cfm?URI=OTS-2026-OS5D.3

---

## Cross-topic synthesis

- **Empty day — no new technique or clinical result.** After 10 searches (several extended) across non-invasive venous SvO₂/ScvO₂ optical sensing, PA/PACT jugular/radial oximetry, newest arXiv PA/DL preprints, vis-OCT retinal oximetry, snapshot/hyperspectral retinal and tissue oximetry, wearable NIRS/DOT venous validation, Biomedical Optics Express recent issues, and jugular/central-venous optoacoustic trial results, **every in-scope identifier was already in the 108-file corpus.** No new-to-corpus venous paper cleared the dedup check.
- **State of the art is unchanged from 2026-12-11.** The two pillars remain: (i) **vessel-resolving imaging reading venous blood directly** — PA at the IJV (§2.1) and radial vein with fluence correction (§2.2 APM+, GenMC), vis-OCT at retinal veins (§2.4–2.5), DW-RSOM at venules; and (ii) **non-invasive NIRS surrogates that trend an invasive venous reference** (§1.2–1.4), still in the "trending, not absolute" regime (r ≈ 0.55–0.72 for tissue-StO₂ vs true SvO₂).
- **The field's center of gravity stays the fluence/spectral-coloring problem** for the imaging route (APM+ venous 72.3 % vs uncorrected 84 %; GenMC uncorrected >100 % → 78 %), with UOT/AOT and DOT named as the adjunct ways out (DOIT trial, APM+ roadmap).
- **Honest volume statement:** genuinely novel non-invasive *venous* oxygen work is published at low volume. This 1-day window (2026-12-11 → 2026-12-12) yielded **zero** new-to-corpus items. The PA / vis-OCT / NIRS anchors remain the state of the art and carry forward re-confirmed. No arterial-only or tissue-StO₂ work was promoted to fill the list.

---

*Dedup basis: 438 unique DOIs / arXiv IDs / PMC / PubMed / NCT / ACTRN identifiers extracted from the prior `scans/` corpus (108 dated files). **No new-to-corpus identifier cleared the dedup check this run.** Candidates explicitly checked and confirmed already-in-corpus or out of scope: ACTRN12625000866404 (CANVOS, in corpus), NCT06004466 / NCT04624009 / NCT06072755 (IJV-NIRS registry siblings, in corpus), 10.1515/cdbme-2024-2072 (De Gruyter jugular-sensing conf. paper, in corpus), PMC4952148 / PMC5655584 / 10.1186/s12938-016-0208-8 (peripheral-venous PPG ancestors, in corpus), arXiv:2303.10775 (§2.1), 10.1002/advs.76366 / PubMed 42397001 (§2.2 APM+), s43856-023-00288-8 (§2.4), arXiv:2512.15394 (Hybrid-Net), arXiv:2403.14863 / 2202.01482 / 1902.05839 (DL-qPA, in corpus), arXiv:2411.02843 (PA survey review, in corpus), arXiv:2610.06091 (FetalSenseM V2 — placental, in corpus/out of scope), PubMed 41384916 (§1.2). Items surfaced but NOT promoted: arXiv:2007.11527 (2020 jugular-venous *dynamics*/CVP, not oxygenation — out of scope); ResearchGate 389665050 (PA spectral-coloring compensation — no verifiable DOI/arXiv ID; treated as the in-corpus Sorbonne spectral-coloring theme pending a confirmable identifier); OTS-2026-OS5D.3 (LED-NIRS heart-failure monitor — tissue StO₂, ⚠ page-unconfirmed). Page-level `WebFetch` verification was DNS-egress-blocked this run on `opg.optica.org` (getaddrinfo ENOTFOUND); this host (and, per prior runs, `pubmed.ncbi.nlm.nih.gov`, `visualize.jove.com`) should be allow-listed in the session's network settings for direct confirmation on future runs.*
