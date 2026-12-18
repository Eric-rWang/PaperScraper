# Venous Blood Oxygen Research Scan — 2026-12-18

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous O₂); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic, NIRS, diffuse optical, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Ranking criterion:** relevance to **non-invasive VENOUS** (not arterial) blood oxygen. Tissue-level oxygenation (StO₂ / VO₂) is flagged as such wherever it is not true intravascular SvO₂.

---

## ⚠️ Run-condition caveat — READ FIRST

**This session's network policy blocked outbound HTTPS to every scholarly host** (PubMed, PMC, arXiv, Springer, Wiley/`doi.org`, Optica/`opg.optica.org`, De Gruyter all returned `403 connect_rejected` through the egress proxy; WebFetch returned `ENOTFOUND` / host-not-allowed for all of them). **`WebSearch` worked; `WebFetch` and `curl` did not.**

Consequence: **unlike prior runs, no source page could be opened and re-read this run.** All titles, authors, years, venues, DOIs and numeric results below are taken from **WebSearch result snippets only** and are marked **[snippet-verified only — source page NOT fetched this run]**. Items already in the corpus were cross-checked against prior dated scan files on disk (that verification is solid); genuinely new items could not be opened to confirm their metadata. Treat all new-item metadata as provisional pending a run with network access to the publishers.

*To restore full verification on future runs, the session's network settings need to allow at least: `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `link.springer.com`, `doi.org`, `opg.optica.org`, `onlinelibrary.wiley.com`, `www.degruyterbrill.com`.*

---

## Honest state of the field this run

- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** **No genuinely new venous-specific paper surfaced today.** The strongest items remain the same recurring anchors already in the corpus. True non-invasive *venous* work continues to publish at very low volume; the newest venous-specific items (the jugular optical-sensing De Gruyter paper, the sternal-PPG journal version, the CRRT-circuit Kidney Week abstract) were all already logged in prior scans. I have not padded Topic 1 with arterial SpO₂ work.
- **Topic 2 (optical imaging):** **Three genuinely new items** surfaced, **all photoacoustic/HSI and all tissue-level (StO₂), not true intravascular SvO₂** — so none displaces the established true-venous anchors. They are logged below in a clearly-marked "New to corpus this run" subsection with honest (lower) venous-relevance scores.

---

# TOPIC 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*No new venous-specific publication today. The top 5 are the standing anchors, all previously surfaced; re-confirmed this run only against corpus files and WebSearch snippets (source pages could not be fetched — see caveat).*

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; re-confirmed vs corpus only this run)*
- **Authors:** (as logged in corpus) — research group developing continuous jugular SvO₂ / oxygen-extraction estimation.
- **Year / Venue:** 2024–2025 (per prior scans).
- **Link/DOI:** carried from corpus; **source page NOT fetched this run** (host blocked).
- **Relevance:** **9.5/10** — directly targets true intravascular venous saturation (IJV) non-invasively, plus oxygen-extraction ratio.
- **Novelty:** The field's clearest attempt at *continuous* non-invasive true-venous saturation at a central-adjacent vessel, moving beyond single-point estimates toward OER.
- **Integration insight:** Remains the Topic-1 reference point against which optical-imaging approaches (Topic 2) should be benchmarked — same anatomical target (IJV) as the photoacoustic jugular anchor (§2.1), enabling cross-modality comparison.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced; re-confirmed via WebSearch snippet)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty.
- **Year / Venue:** 2024, *Current Directions in Biomedical Engineering* (De Gruyter), doi:10.1515/cdbme-2024-2072 (open access). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — pulse-oximeter-like optical sensor at the (external) jugular vein for continuous non-invasive SvO₂.
- **Novelty:** Small proof-of-concept (≈3 subjects) with estimates in the healthy venous range; a prior corpus note records a strong calibration (r²≈0.95) against measured SvO₂ in related work by the same group.
- **Integration insight:** Optical, surface, continuous, true-venous target — the most direct NIRS-class analogue to the photoacoustic jugular approach; a natural low-cost screening companion to imaging methods.

### 1.3 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced — full journal version noted 2026-12-15; re-confirmed via snippet)*
- **Year / Venue:** 2026, *Medical & Biological Engineering & Computing* (Springer), doi:10.1007/s11517-026-03648-3. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — derives a non-invasive sternal saturation from PPG of intramedullary blood flow, calibrated against pulmonary-artery SvO₂; authors frame it as supporting further technical development, not clinical use yet.
- **Novelty:** Unusual anatomical site (sternum/intramedullary) for a surface optical SvO₂ surrogate.
- **Integration insight:** Expands the menu of surface sites beyond jugular/finger; relevant to where an optical-imaging probe might be placed for central-venous representativeness.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed vs corpus)*
- **Year / Venue:** device/method literature + ongoing trials (ClinicalTrials.gov NCT04778150 liver transplant, NCT04624009 critically ill — both listed completed ~2024; no posted results found).
- **Relevance:** **7.5/10** — commercial jugular-NIRS aimed at ScvO₂ surrogacy; the nearest-to-translation true-venous optical device.
- **Novelty:** Commercialization pathway; trials specifically test jugular-venous saturation as a stand-in for ScvO₂/SvO₂.
- **Integration insight:** Benchmark for clinical acceptability thresholds any imaging method must beat; the trials define the reference comparators (ScvO₂, SvO₂) imaging work should adopt.

### 1.5 — NIRS for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed vs corpus)*
- **Relevance:** **7/10** — NIRS-based SvO₂ estimation in a defined surgical cohort; true mixed-venous target.
- **Novelty:** Couples SvO₂ estimation with cardiac-output inference in a prospective perioperative setting.
- **Integration insight:** Demonstrates clinical-cohort validation design (vs PA-catheter) that optical-imaging studies should emulate.

**Standing Topic-1 leads carried forward (unchanged, already in corpus):** Proof-of-concept peripheral venous SvO₂ via arterio-venous compliance pulse-modulation (PMC5437414; ~93% in 10 volunteers, needs refinement per 2016 co-oximetry follow-up PMC5655584); Multi-optical sensing for SvO₂ + hematocrit trends in extracorporeal circulation tubing (first logged 2026-11-21); Correlation of cerebral NIRS + Hoffman Index with ScvO₂ in pediatric congenital-heart surgery (first logged 2026-12-11); jugular transcutaneous NIRS for ScvO₂ in pediatric cardiac surgery (PubMed 32490634, r≈0.91); **CRRT-circuit optical venous-oximetry sensor** (ASN Kidney Week 2026, controlId 4556555; 9 patients, bias vs PA-catheter SvO₂ 7.1%, 95% LoA −12.3%/+26.4% — too wide; extracorporeal, not surface-noninvasive; relevance ≈4.5/10, kept on ledger, **re-seen in WebSearch this run, still abstract-only**).

---

# TOPIC 2 — Optical imaging techniques for non-invasive venous blood oxygen

*Top 5 = the standing true-venous-relevant imaging anchors (all previously surfaced). Three genuinely NEW items this run are logged in §2.NEW — all are tissue-level StO₂ (not intravascular SvO₂), so they are honestly scored below the anchors and do not displace them.*

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed via snippet)*
- **Year / Venue / Link:** 2023, arXiv:2303.10775 (+ journal version in corpus). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — dual-wavelength PAT+US images the IJV and estimates sijvO₂ ≈ 72 ± 7% in 7 healthy volunteers. True intravascular venous saturation, central-adjacent vessel.
- **Novelty:** Demonstrated depth-resolved, vessel-specific venous oximetry in humans at a clinically meaningful site.
- **Integration insight:** The direct imaging counterpart to Topic-1 §1.1/§1.2 — same IJV target, enabling head-to-head cross-modality validation.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+) *(previously surfaced; re-confirmed via snippet)*
- **Authors / Venue:** Sastry et al., 2026, *Advanced Science*, doi:10.1002/advs.76366 (PubMed 42397001; Caltech coilab PDF). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — estimates venous sO₂ in radial artery–vein pairs in 8 healthy adults; APM+ corrects intra-vessel fluence, giving venous sO₂ median ≈72.3% (IQR 8.9%) vs the much wider spread of the traditional LUM method. *(Reported LUM/APM+ figures vary across snippet versions — treat exact numbers cautiously.)*
- **Novelty:** Uses the fact that arterial sO₂ >95% in healthy subjects as an in-vivo fluence calibrator, tightening deep-tissue venous estimates.
- **Integration insight:** Addresses the central spectral-coloring/fluence problem that limits quantitative venous PA oximetry at depth — a methodological enabler for §2.1-style work.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed vs corpus)*
- **Year / Venue:** 2024, *Biomedical Optics Express* 15(5):2741 (opg.optica.org). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — PACT visualizes transient oxygenation variations inside human veins during fist-clenching; intravascular, venous-inclusive.
- **Novelty:** Exploits oxygenation heterogeneity as endogenous contrast for intravascular flow/oxygen mapping.
- **Integration insight:** Links venous oxygenation to dynamic hemodynamics — relevant to OER-style endpoints (§1.1).

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed vs corpus)*
- **Year / Venue:** 2023, *Communications Medicine* (Nature), s43856-023-00288-8. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.5/10** — depth-resolved retinal arterial AND venous sO₂; adaptively removes vessel-specific spectral contaminants (RMSE≈2.1% vs pulse-ox in arteries; venous repeatability SD≈2.3%; healthy arterial/venous ≈95%/72% across 18 participants).
- **Novelty:** Removes spectral contaminants that previously limited human vis-OCT venous reliability.
- **Integration insight:** Most mature vessel-resolved *venous* optical oximetry in humans; its decoloring strategy is conceptually transferable to PA (cf. §2.2).

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed vs corpus)*
- **Relevance:** **7/10** — pixel-wise retinal sO₂ (arteries + veins) via dynamic multiple-scattering contrast.
- **Novelty:** Turns a confound (multiple scattering) into oximetric signal; finer spatial resolution than vessel-averaged methods.
- **Integration insight:** Pushes vis-OCT toward capillary/venule-level venous mapping — complements §2.4.

**Also standing in corpus (Topic 2, unchanged):** Feasibility of continuous microvascular tissue-oxygenation monitoring with discrete optical semiconductor devices (first logged 2026-11-22); Hybrid-Net DL-qPA fluence-free oxygenation (arXiv:2512.15394 / PubMed 41990476); deep-learning quantitative spectroscopic PA segmentation+sO₂ (PubMed 41990476); blood-mimicking dye phantoms for PA oximetry accuracy; diffusion-corrected Beer-Lambert vis-OCT for retinal vessels (10.1007/s11517-026-03563-7); ULM+PA planar-matrix-array 3D perfusion+oxygenation (arXiv:2608.19823, Davenet et al., Aug 2026 — in vitro, 60–95% sO₂ at 5 wavelengths, logged prior runs); 3D-PAULM (bioRxiv/npj 2026); SPIE 2026 whole-blood diffuse-reflectance HSI algorithm comparison (10.1117/12.3081303, logged 2026-12-09); hyperspectral snapshot/flap-monitoring items; HSI kidney-malperfusion/venous-congestion porcine model (MDPI Electronics 14(17):3439, 2025).

---

## §2.NEW — Genuinely new to corpus this run (all tissue-level StO₂, honestly scored below anchors)

> ⚠️ All three are **[snippet-verified only — source page NOT fetched this run]** and are **tissue-level oxygenation (StO₂), NOT true intravascular venous SvO₂.** They are logged for the ledger, not to displace the venous anchors above.

### 2.NEW-1 — ⭐ NEW — Early Detection and Exploratory Differentiation of Arterial and Venous Malperfusion Using Hyperspectral Imaging in a Porcine Gracilis Flap Model
- **Year / Venue / Link:** 2026, *Oral and Maxillofacial Surgery* (Springer), doi:10.1007/s10006-026-01684-9 (PubMed 43193691). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **6/10** — the most venous-*relevant* new item: HSI tracks StO₂ after **venous** vs arterial occlusion in a flap model. StO₂ dropped significantly from ~2 min after venous occlusion, but the snippet states HSI **did not reliably differentiate** arterial from venous occlusion. Preclinical, tissue-level (StO₂), not intravascular SvO₂.
- **Novelty:** Direct experimental interrogation of whether surface HSI StO₂ can distinguish a *venous* compromise — the exact discrimination problem for venous-selective optical oximetry.
- **Integration insight:** A cautionary data point: tissue StO₂ responds to venous occlusion but is not venous-specific, reinforcing why vessel-resolved methods (vis-OCT §2.4/§2.5, PA §2.1) are needed to isolate true venous saturation.

### 2.NEW-2 — ⭐ NEW — A Point-of-Care Photoacoustic Imaging System for Deep Tissue Oxygenation Assessment
- **Year / Venue / Link:** 2026, *Journal of Ultrasound in Medicine* 45:S21–S22 (AIUM 2026 Annual Convention Proceedings, conference abstract), doi:10.1002/jum.18_70556. **[snippet-verified only — abstract only; full text/methods not available this run]**
- **Relevance:** **4.5/10** — point-of-care PA hardware for deep-tissue oxygenation. Tissue-level, not venous-specific; abstract gives no venous SvO₂ endpoint in the snippet.
- **Novelty:** Portable/POC PA oxygenation hardware — relevant to translation/form-factor rather than venous specificity.
- **Integration insight:** Instrumentation enabler; a POC PA platform could host venous-oximetry methods (§2.1/§2.2) if vessel-resolved analysis is added.

### 2.NEW-3 — ⭐ NEW — Photoacoustic Imaging of Muscle Tissue Oxygenation as a Noninvasive Biomarker in Mouse Models of Sickle Cell Disease
- **Authors / Venue / Link:** Morin et al., 2026, *Molecular Imaging and Biology* (Springer), doi:10.1007/s11307-026-02095-8 (PubMed 41811585). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **4/10** — preclinical PA muscle **tissue** StO₂ as a disease biomarker; not intravascular venous saturation, mouse model.
- **Novelty:** Couples optical specificity with ultrasound depth to track muscle oxygenation longitudinally in a disease model.
- **Integration insight:** Reinforces PA's depth/specificity value proposition; venous relevance is indirect (muscle StO₂ reflects local O₂ extraction, a venous-adjacent quantity), but it is not venous-selective.

---

## Cross-topic synthesis

1. **A quiet run with a restricted network.** The dominant fact this run is operational: the session could not reach any publisher host, so **nothing could be re-fetched or independently metadata-verified** — a departure from prior runs that explicitly re-confirmed items via PubMed/Springer snippets. Treat today's new-item metadata as provisional. (Fix: allow the scholarly hosts listed in the caveat.)

2. **Topic 1 remains genuinely sparse.** No new non-invasive venous-specific paper appeared; the true-venous frontier is still the same handful of jugular/sternal/CRRT efforts, none regulatory-cleared, most with wide limits of agreement vs PA-catheter reference. This is the honest state, not a scanning gap — commercial wearables remain arterial-SpO₂ only.

3. **The recurring methodological divide is sharpened by today's new HSI item (§2.NEW-1).** Surface **tissue** StO₂ (HSI, bulk NIRS, muscle PA) responds to venous events but cannot cleanly isolate venous blood — the gracilis-flap result explicitly failed to differentiate venous from arterial occlusion. This is exactly why **vessel-resolved** modalities carry the venous-specific burden: PA of the IJV (§2.1) and vis-OCT retinal oximetry (§2.4/§2.5) remain the only methods demonstrating true intravascular venous sO₂ in humans.

4. **Convergent anatomical targets.** Topic 1's strongest device (§1.1 continuous IJV SvO₂) and Topic 2's anchor (§2.1 PA of IJV) share the internal jugular vein, making cross-modality human validation unusually tractable — the single most actionable integration opportunity in the corpus.

5. **Fluence/spectral-coloring correction is the shared enabler.** APM+ (§2.2) in PA and ADS-vis-OCT spectral-contaminant removal (§2.4) are the same problem solved in two modalities; progress on either transfers conceptually to the other and is the main lever for turning qualitative venous contrast into quantitative SvO₂.

---

*Generated 2026-12-18. Metadata this run is snippet-verified only (WebFetch/curl to all scholarly hosts blocked by session network policy); corpus de-duplication was performed against on-disk prior scan files and is reliable.*
