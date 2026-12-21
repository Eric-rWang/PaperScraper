# Venous Blood Oxygen Research Scan — 2026-12-21

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous O₂); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic, NIRS, diffuse optical, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Ranking criterion:** relevance to **non-invasive VENOUS** (not arterial) blood oxygen. Tissue-level oxygenation (StO₂ / VO₂) is flagged as such wherever it is not true intravascular SvO₂.

---

## ⚠️ Run-condition caveat — READ FIRST

**This session's network policy again blocked outbound HTTPS to every scholarly host.** `WebSearch` worked normally, but `WebFetch` returned `ENOTFOUND` / host-not-allowed for arxiv.org, pmc.ncbi.nlm.nih.gov, and a university host (coilab.caltech.edu) — the same pattern as the 2026-12-18 run. Testing stopped after three representative hosts failed identically.

Consequence: **no source page could be opened and re-read this run.** All titles, authors, years, venues, DOIs and numeric results below are taken from **WebSearch result snippets only** and/or **carried forward from prior dated scan files on disk**, and are marked **[snippet-verified only — source page NOT fetched this run]**. Corpus de-duplication (cross-checking against prior dated scans on disk) is solid; new-item metadata would be provisional — but see below, there are **no new items** this run.

*To restore full verification on future runs, the session's network settings need to allow at least: `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `link.springer.com`, `doi.org`, `opg.optica.org`, `onlinelibrary.wiley.com`, `www.degruyterbrill.com`, `thieme-connect.com`.*

---

## Honest state of the field this run

- **No genuinely new paper surfaced in either topic today.** Across ~8 targeted WebSearches (venous SvO₂/ScvO₂ jugular optical sensing; photoacoustic venous oximetry incl. deep/hepatic/femoral vein; visible-light OCT retinal oximetry; non-invasive ScvO₂ NIRS; hyperspectral flap/venous-congestion; diffuse optical tomography venous; SFDI venous; and a broad "December 2026" extended search), **every relevant hit was an item already in the corpus.** The three items that were new on 2026-12-18 (porcine gracilis-flap HSI malperfusion; AIUM point-of-care PA; PA muscle-oxygenation in sickle-cell mice) are now logged and are **not** re-surfaced here except as corpus notes.
- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** sparse as ever. The strongest items remain the standing jugular/sternal/NIRS anchors; no new true-venous publication appeared in the one-day window. No arterial-SpO₂ padding added.
- **Topic 2 (optical imaging):** the top 5 remain the standing true-venous-relevant imaging anchors (PA of the IJV, APM+ PA, PACT intravascular flow, ADS-vis-OCT, dynamic-scattering vis-OCT). No new imaging paper displaced them.

This is the honest state of a low-volume niche on a single calendar day, not a scanning gap. Genuinely novel non-invasive *venous* work publishes at low volume, so the ranked lists below are the standing anchors, all **previously surfaced**, with honest relevance scores.

---

# TOPIC 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*No new venous-specific publication today. The top 5 are the standing anchors, all previously surfaced; re-confirmed this run against corpus files and WebSearch snippets only (source pages could not be fetched — see caveat).*

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; re-confirmed vs corpus only this run)*
- **Authors:** (as logged in corpus) — research group developing continuous jugular SvO₂ / oxygen-extraction estimation.
- **Year / Venue:** 2024–2025 (per prior scans).
- **Link/DOI:** carried from corpus; **source page NOT fetched this run** (host blocked). The CANVOS ICU validation trial (ANZCTR ACTRN12625000866404) is the clinical-translation vehicle for this device line.
- **Relevance:** **9.5/10** — directly targets true intravascular venous saturation (IJV) non-invasively, plus oxygen-extraction ratio.
- **Novelty:** The field's clearest attempt at *continuous* non-invasive true-venous saturation at a central-adjacent vessel, moving beyond single-point estimates toward OER.
- **Integration insight:** Remains the Topic-1 reference point against which optical-imaging approaches (Topic 2) should be benchmarked — same anatomical target (IJV) as the photoacoustic jugular anchor (§2.1), enabling cross-modality comparison.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced; re-confirmed via WebSearch snippet)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty.
- **Year / Venue:** 2024, *Current Directions in Biomedical Engineering* (De Gruyter), doi:10.1515/cdbme-2024-2072 (open access). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — pulse-oximeter-like optical sensor at the (external) jugular vein for continuous non-invasive SvO₂. Snippet re-confirms the authors' framing that, at writing, no commercial device offered a continuous non-invasive SvO₂ estimate.
- **Novelty:** Small proof-of-concept (≈3 subjects) with estimates in the healthy venous range; a prior corpus note records a strong calibration (r²≈0.95) against measured SvO₂ in related work by the same group.
- **Integration insight:** Optical, surface, continuous, true-venous target — the most direct NIRS-class analogue to the photoacoustic jugular approach; a natural low-cost screening companion to imaging methods.

### 1.3 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced — full journal version noted 2026-12-15; re-confirmed via snippet)*
- **Year / Venue:** 2026, *Medical & Biological Engineering & Computing* (Springer), doi:10.1007/s11517-026-03648-3. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — derives a non-invasive sternal saturation from PPG of intramedullary blood flow, calibrated against pulmonary-artery SvO₂; authors frame it as supporting further technical development, not clinical use yet.
- **Novelty:** Unusual anatomical site (sternum/intramedullary) for a surface optical SvO₂ surrogate.
- **Integration insight:** Expands the menu of surface sites beyond jugular/finger; relevant to where an optical-imaging probe might be placed for central-venous representativeness.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed vs corpus/snippet)*
- **Year / Venue:** device/method literature + ongoing trials (ClinicalTrials.gov NCT04778150 liver transplant SjvO₂; NCT04624009 critically ill — jugular SjvO₂ by NIRS as ScvO₂ surrogate). Both trials last-updated ~2023–2024; no posted results found this run.
- **Relevance:** **7.5/10** — commercial jugular-NIRS aimed at ScvO₂ surrogacy; the nearest-to-translation true-venous optical device.
- **Novelty:** Commercialization pathway; trials specifically test jugular-venous saturation as a stand-in for ScvO₂/SvO₂.
- **Integration insight:** Benchmark for clinical acceptability thresholds any imaging method must beat; the trials define the reference comparators (ScvO₂, SvO₂) imaging work should adopt.

### 1.5 — NIRS for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed vs corpus)*
- **Relevance:** **7/10** — NIRS-based SvO₂ estimation in a defined surgical cohort; true mixed-venous target.
- **Novelty:** Couples SvO₂ estimation with cardiac-output inference in a prospective perioperative setting.
- **Integration insight:** Demonstrates clinical-cohort validation design (vs PA-catheter) that optical-imaging studies should emulate.

**Also standing in corpus (Topic 1, unchanged):** continuous IJV reflectance-oximetry neck sensor (CANVOS ICV trial, ANZCTR ACTRN12625000866404); sublingual-vein NIRS ScvO₂ (*Technology and Health Care*, 2022, thc202793); jugular transcutaneous NIRS in pediatric congenital cardiac surgery (PMC7491293, 2020); mixed-venous tracking via cerebral NIRS oximetry (PMC10709586, 2023, retrospective); thenar StO₂ as ScvO₂ surrogate (NCT02476630); multi-channel NIRS for IJV saturation change (Optics Letters, 2024); respiration-locked NIRS vs invasive central-venous reference (Yodh group); artificial-venous-pulse / venous-blood-volume-modulation oximetry (Loughborough thesis; *Physiological Measurement* 28(8):012, 2007); light-absorption cuff-stimulation venous method (*BioMedical Eng. Online* 2016, RMSE 5.31, r 0.72). *(All older than the one-day window; carried for the site/method map.)*

---

# TOPIC 2 — Optical imaging techniques for non-invasive venous blood oxygen

*Top 5 = the standing true-venous-relevant imaging anchors (all previously surfaced). No new item this run.*

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed via snippet)*
- **Year / Venue / Link:** 2023, arXiv:2303.10775 (+ journal version in corpus). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — dual-wavelength PAT+US images the IJV and estimates sijvO₂ ≈ 66–72% in 7 healthy volunteers (snippet this run reports CA/IJV ≈ 96%/66%). True intravascular venous saturation, central-adjacent vessel; authors propose extension to hepatic/femoral/renal veins.
- **Novelty:** Demonstrated depth-resolved, vessel-specific venous oximetry in humans at a clinically meaningful site.
- **Integration insight:** The direct imaging counterpart to Topic-1 §1.1/§1.2 — same IJV target, enabling head-to-head cross-modality validation.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+) *(previously surfaced; re-confirmed via snippet)*
- **Authors / Venue:** Sastry et al., 2026, *Advanced Science*, doi:10.1002/advs.76366 (PubMed 42397001; Caltech coilab PDF). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — estimates venous sO₂ in radial artery–vein pairs in 8 healthy adults; APM+ uses the fact that healthy arterial sO₂ >95% as an in-vivo fluence calibrator, giving venous sO₂ median ≈72% vs the much wider spread of the traditional LUM method. *(Exact LUM/APM+ figures vary across snippet versions — treat cautiously; forearm, not deep-vein.)*
- **Novelty:** In-vivo fluence calibration from the arterial prior, tightening deep-tissue venous estimates.
- **Integration insight:** Addresses the central spectral-coloring/fluence problem that limits quantitative venous PA oximetry at depth — a methodological enabler for §2.1-style work.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed vs corpus)*
- **Year / Venue:** 2024, *Biomedical Optics Express* 15(5):2741 (opg.optica.org). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — PACT visualizes transient oxygenation variations inside human veins during fist-clenching; intravascular, venous-inclusive.
- **Novelty:** Exploits oxygenation heterogeneity as endogenous contrast for intravascular flow/oxygen mapping.
- **Integration insight:** Links venous oxygenation to dynamic hemodynamics — relevant to OER-style endpoints (§1.1).

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed vs corpus/snippet)*
- **Authors / Year / Venue:** Rubinoff et al., 2023, *Communications Medicine* (Nature), s43856-023-00288-8. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.5/10** — depth-resolved retinal arterial AND venous sO₂; adaptively removes vessel-specific spectral contaminants (RMSE≈2.1% vs pulse-ox in arteries; venous repeatability SD≈2.3%; healthy arterial/venous ≈95%/72% across 18 participants).
- **Novelty:** Removes spectral contaminants that previously limited human vis-OCT venous reliability.
- **Integration insight:** Most mature vessel-resolved *venous* optical oximetry in humans; its decoloring strategy is conceptually transferable to PA (cf. §2.2).

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed vs corpus)*
- **Relevance:** **7/10** — pixel-wise retinal sO₂ (arteries + veins) via dynamic multiple-scattering contrast.
- **Novelty:** Turns a confound (multiple scattering) into oximetric signal; finer spatial resolution than vessel-averaged methods.
- **Integration insight:** Pushes vis-OCT toward capillary/venule-level venous mapping — complements §2.4.

**Also standing in corpus (Topic 2, unchanged):** Photoacoustic vector tomography for deep hemodynamic imaging (Zhang et al., *Nature Biomed. Eng.*, 2023 — veins >5 mm deep in hands/arms); feasibility of continuous microvascular tissue-oxygenation monitoring with discrete optical semiconductor devices (first logged 2026-11-22); Hybrid-Net / DL quantitative-PA fluence-free oxygenation (arXiv:2512.15394, Dec 2025; PubMed 41990476 — already a recurring anchor); blood-mimicking dye phantoms for PA oximetry accuracy; diffusion-corrected Beer-Lambert vis-OCT for retinal vessels (10.1007/s11517-026-03563-7); ULM+PA planar-matrix-array 3D perfusion+oxygenation (arXiv:2608.19823, Davenet et al., Aug 2026 — in vitro, 60–95% sO₂ at 5 wavelengths); 3D-PAULM (bioRxiv/npj 2026); SPIE 2026 whole-blood diffuse-reflectance HSI algorithm comparison (10.1117/12.3081303, logged 2026-12-09); **Next-Generation Flap Monitoring HSI systematic review/meta-analysis** (Thieme, 10.1055/a-2660-4344 / PMC12858309, Jan 2026 — first logged 2026-12-09; tissue StO₂, venous-congestion-relevant); HSI kidney-malperfusion/venous-congestion porcine model (MDPI Electronics 14(17):3439, 2025); multi-modal DOSI venous sO₂ on thenar (*J. Biomed. Opt.*); frequency-domain DOS non-invasive SvO₂ feasibility (BU thesis, 2021); SFDI skin-flap/forearm occlusion StO₂ (first-in-human pilot). **Now logged from 2026-12-18 (tissue-level StO₂, not intravascular SvO₂):** porcine gracilis-flap HSI arterial-vs-venous malperfusion (10.1007/s10006-026-01684-9, PubMed 43193691); AIUM 2026 point-of-care PA deep-tissue oxygenation abstract (10.1002/jum.18_70556); PA muscle-oxygenation biomarker in sickle-cell mice (Morin et al., 10.1007/s11307-026-02095-8, PubMed 41811585).

---

## Cross-topic synthesis

1. **A quiet run, again network-restricted.** The session could reach WebSearch but no publisher host, so **nothing could be re-fetched or independently metadata-verified** — identical to 2026-12-18. More importantly, **no new paper appeared in either topic**: every relevant search hit was already in the corpus. Treat this as an honest low-volume day, not a gap. (Fix for verification: allow the scholarly hosts in the caveat.)

2. **Topic 1 remains genuinely sparse.** The true-venous frontier is still the same handful of jugular/sternal/NIRS efforts (§1.1–§1.5), none regulatory-cleared, most with wide limits of agreement vs the PA-catheter reference. Commercial wearables remain arterial-SpO₂ only; there is no cleared continuous non-invasive SvO₂/ScvO₂ product.

3. **The methodological divide holds.** Surface **tissue** StO₂ (HSI, bulk NIRS, muscle PA — including last run's gracilis-flap item that failed to differentiate venous from arterial occlusion) responds to venous events but cannot isolate venous blood. **Vessel-resolved** modalities therefore carry the venous-specific burden: PA of the IJV (§2.1) and vis-OCT retinal oximetry (§2.4/§2.5) remain the only methods demonstrating true intravascular venous sO₂ in humans.

4. **Convergent anatomical targets.** Topic 1's strongest device (§1.1 continuous IJV SvO₂, with the CANVOS ICU trial as its validation vehicle) and Topic 2's anchor (§2.1 PA of the IJV) share the internal jugular vein — making cross-modality human validation unusually tractable and the single most actionable integration opportunity in the corpus.

5. **Fluence/spectral-coloring correction is the shared enabler.** APM+'s arterial-prior fluence calibration (§2.2) and ADS-vis-OCT's spectral-contaminant removal (§2.4) solve the same problem in two modalities; progress on either transfers conceptually and is the main lever for turning qualitative venous contrast into quantitative SvO₂.

---

*Generated 2026-12-21. No new papers surfaced in either topic this run; the ranked lists are standing corpus anchors with honest relevance scores. Metadata is snippet-verified only (WebFetch/curl to all scholarly hosts blocked by session network policy — arxiv.org, pmc.ncbi.nlm.nih.gov, coilab.caltech.edu all returned ENOTFOUND); corpus de-duplication was performed against on-disk prior scan files and is reliable.*
