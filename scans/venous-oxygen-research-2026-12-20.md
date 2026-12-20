# Venous Blood Oxygen Research Scan — 2026-12-20

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous O₂); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic, NIRS, diffuse optical, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Ranking criterion:** relevance to **non-invasive VENOUS** (not arterial) blood oxygen. Tissue-level oxygenation (StO₂ / VO₂) is flagged as such wherever it is not true intravascular SvO₂.

---

## ⚠️ Run-condition caveat — READ FIRST

**This session's network policy again blocked outbound HTTPS to the scholarly hosts** (`WebFetch` to `arxiv.org` and `pubmed.ncbi.nlm.nih.gov` both returned `getaddrinfo ENOTFOUND` through the egress proxy — i.e., host-not-allowed). **`WebSearch` worked; `WebFetch`/`curl` to publisher/preprint hosts did not.**

Consequence: as on the 2026-12-18 run, **no source page could be opened and re-read this run.** All titles, authors, years, venues, DOIs and numeric results below are taken from **WebSearch result snippets only** and are marked **[snippet-verified only — source page NOT fetched this run]**. Items already in the corpus were cross-checked against prior dated scan files on disk (that de-duplication is reliable); genuinely new items could not be opened to confirm their metadata — treat their metadata as provisional.

*To restore full verification on future runs, allow at least: `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `link.springer.com`, `doi.org`, `opg.optica.org`, `onlinelibrary.wiley.com`, `www.spiedigitallibrary.org`, `www.degruyterbrill.com`.*

---

## Honest state of the field this run

- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** **No genuinely new venous-specific paper surfaced today.** The standing anchors (jugular SvO₂/OER device, jugular optical sensing, sternal PPG, jugular-NIRS trials/devices, off-pump CABG NIRS) are unchanged. One useful metadata upgrade: the flagship IEEE EMBC 2025 jugular SvO₂/oxygen-extraction paper (§1.1) now surfaces with a resolvable DOI (**10.1109/embc58623.2025.11254941**), logged below. True non-invasive *venous* work continues to publish at very low volume. No arterial-only SpO₂ padding added.
- **Topic 2 (optical imaging):** **No new true-intravascular-venous imaging paper.** The top 5 remain the established venous-relevant anchors (PA of the IJV; APM+; PACT flow/oxygenation; vis-OCT retinal oximetry ×2). **Two items are genuinely new to the corpus** — a Feb-2026 quantitative-PA *review* and an Oct-2026 spinal-cord HSI+laser-speckle *platform* — **both method/tissue-level, neither venous-specific**; they are logged in §2.NEW with honest (low) venous-relevance scores and do not displace the anchors.

---

# TOPIC 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*No new venous-specific publication today. The top 5 are the standing anchors, all previously surfaced; re-confirmed this run against corpus files + WebSearch snippets (source pages could not be fetched — see caveat).*

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; DOI resolved this run)*
- **Year / Venue / Link:** 2025, *IEEE EMBC 2025* proceedings, **doi:10.1109/embc58623.2025.11254941**. **[snippet-verified only — source page NOT fetched this run]**
- **Authors:** research group developing continuous jugular SvO₂ / oxygen-extraction estimation (full author list not fetchable this run; ~6 healthy-adult proof-of-concept per snippet).
- **Relevance:** **9.5/10** — directly targets true intravascular venous saturation (IJV) non-invasively, plus oxygen-extraction ratio.
- **Novelty:** The field's clearest attempt at *continuous* non-invasive true-venous saturation at a central-adjacent vessel, moving beyond single-point estimates toward OER; the authors flag the need for larger validation against blood-gas analysis.
- **Integration insight:** Topic-1 reference point against which optical-imaging approaches (Topic 2) should be benchmarked — same anatomical target (IJV) as the photoacoustic jugular anchor (§2.1), enabling direct cross-modality comparison.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced; re-confirmed via snippet)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty.
- **Year / Venue:** 2024, *Current Directions in Biomedical Engineering* (De Gruyter), doi:10.1515/cdbme-2024-2072 (open access). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — pulse-oximeter-like optical sensor at the (external) jugular vein for continuous non-invasive SvO₂.
- **Novelty:** Small proof-of-concept (≈3 subjects) with estimates in the healthy venous range; prior corpus note records strong calibration (r²≈0.95) against measured SvO₂ in related work by the same group.
- **Integration insight:** Optical, surface, continuous, true-venous target — the most direct NIRS-class analogue to the photoacoustic jugular approach; a natural low-cost screening companion to imaging methods.

### 1.3 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced — full journal version noted 2026-12-15; re-confirmed via snippet)*
- **Year / Venue:** 2026, *Medical & Biological Engineering & Computing* (Springer), doi:10.1007/s11517-026-03648-3. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — derives a non-invasive sternal saturation from PPG of intramedullary blood flow, calibrated against pulmonary-artery SvO₂; framed as supporting further technical development, not clinical use yet.
- **Novelty:** Unusual anatomical site (sternum/intramedullary) for a surface optical SvO₂ surrogate.
- **Integration insight:** Expands the menu of surface sites beyond jugular/finger; relevant to where an optical-imaging probe might be placed for central-venous representativeness.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed vs corpus + snippet)*
- **Year / Venue:** device/method literature + ongoing trials (ClinicalTrials.gov NCT04778150 liver transplant, NCT04624009 critically ill — both listed completed ~2024; no posted results found).
- **Relevance:** **7.5/10** — commercial jugular-NIRS aimed at ScvO₂ surrogacy; the nearest-to-translation true-venous optical device. Trial NCT04624009 explicitly tests jugular SjvO₂ as a non-invasive stand-in for ScvO₂.
- **Novelty:** Commercialization pathway; trials specifically test jugular-venous saturation as a surrogate for ScvO₂/SvO₂.
- **Integration insight:** Benchmark for clinical acceptability thresholds any imaging method must beat; trials define the reference comparators (ScvO₂, SvO₂) imaging work should adopt.

### 1.5 — NIRS for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed vs corpus)*
- **Relevance:** **7/10** — NIRS-based SvO₂ estimation in a defined surgical cohort; true mixed-venous target.
- **Novelty:** Couples SvO₂ estimation with cardiac-output inference in a prospective perioperative setting.
- **Integration insight:** Demonstrates clinical-cohort validation design (vs PA-catheter) that optical-imaging studies should emulate.

**Standing Topic-1 leads carried forward (unchanged, already in corpus):** Proof-of-concept peripheral venous SvO₂ via arterio-venous compliance pulse-modulation (PMC5437414; ~93% in 10 volunteers, needs refinement per 2016 co-oximetry follow-up PMC5655584); Multi-optical sensing for SvO₂ + hematocrit trends in extracorporeal circulation tubing (first logged 2026-11-21); Correlation of cerebral NIRS + Hoffman Index with ScvO₂ in pediatric congenital-heart surgery (first logged 2026-12-11); jugular transcutaneous NIRS for ScvO₂ in pediatric cardiac surgery (PMC7491293, r≈0.91); capnodynamic non-invasive SvO₂ trial (NCT06632197); wearable NIRS tissue-oximetry pilot in heart failure (NCT07874386, tissue StO₂ not ScvO₂); **CRRT-circuit optical venous-oximetry sensor** (ASN Kidney Week 2026, controlId 4556555; 9 patients, bias vs PA-catheter SvO₂ 7.1%, 95% LoA −12.3%/+26.4% — too wide; extracorporeal, not surface-noninvasive; relevance ≈4.5/10, **re-seen in WebSearch this run, still abstract-only**).

---

# TOPIC 2 — Optical imaging techniques for non-invasive venous blood oxygen

*Top 5 = the standing true-venous-relevant imaging anchors (all previously surfaced). Two genuinely NEW items this run are logged in §2.NEW — both method/tissue-level (not intravascular SvO₂), honestly scored below the anchors.*

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed via snippet)*
- **Year / Venue / Link:** 2023, arXiv:2303.10775 (+ journal version in corpus). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — dual-wavelength PAT+US images the IJV and estimates sijvO₂ ≈ 72 ± 7% in 7 healthy volunteers. True intravascular venous saturation, central-adjacent vessel.
- **Novelty:** Demonstrated depth-resolved, vessel-specific venous oximetry in humans at a clinically meaningful site.
- **Integration insight:** The direct imaging counterpart to Topic-1 §1.1/§1.2 — same IJV target, enabling head-to-head cross-modality validation.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+) *(previously surfaced; re-confirmed via snippet)*
- **Authors / Venue:** Sastry et al., 2026, *Advanced Science*, doi:10.1002/advs.76366 (PubMed 42397001; Caltech coilab PDF). Online Jul 3 2026, Sept-2026 issue. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — estimates venous sO₂ in radial artery–vein pairs in 8 healthy adults via 3D PAT; uses arterial sO₂ (~97%) as an in-vivo fluence calibrator. Venous sO₂ median ≈72.3% vs conventional linear-unmixing (LUM) ≈75.2% with much wider spread; ex-vivo validated to 1.5 cm tissue depth. *(Exact figures vary across snippet versions — treat cautiously.)*
- **Novelty:** Turns the healthy-arterial-saturation prior into a local fluence reference, tightening deep-tissue venous estimates; authors flag carotid–IJV as a future target.
- **Integration insight:** Addresses the central spectral-coloring/fluence problem limiting quantitative venous PA oximetry at depth — a methodological enabler for §2.1-style IJV work.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed vs corpus)*
- **Year / Venue:** 2024, *Biomedical Optics Express* 15(5):2741 (opg.optica.org). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — PACT visualizes transient oxygenation variations inside human veins during fist-clenching; intravascular, venous-inclusive.
- **Novelty:** Exploits oxygenation heterogeneity as endogenous contrast for intravascular flow/oxygen mapping.
- **Integration insight:** Links venous oxygenation to dynamic hemodynamics — relevant to OER-style endpoints (§1.1).

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed vs corpus + snippet)*
- **Year / Venue:** 2023, *Communications Medicine* (Nature), s43856-023-00288-8. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.5/10** — depth-resolved retinal arterial AND venous sO₂; adaptively removes vessel-specific spectral contaminants (RMSE≈2.1% vs pulse-ox in arteries; venous repeatability SD≈2.3%; healthy arterial/venous ≈95%/72% across 18 participants).
- **Novelty:** Removes spectral contaminants that previously limited human vis-OCT venous reliability.
- **Integration insight:** Most mature vessel-resolved *venous* optical oximetry in humans; its decoloring strategy is conceptually transferable to PA (cf. §2.2).

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed vs corpus)*
- **Relevance:** **7/10** — pixel-wise retinal sO₂ (arteries + veins) via dynamic multiple-scattering contrast.
- **Novelty:** Turns a confound (multiple scattering) into oximetric signal; finer spatial resolution than vessel-averaged methods.
- **Integration insight:** Pushes vis-OCT toward capillary/venule-level venous mapping — complements §2.4.

**Also standing in corpus (Topic 2, unchanged):** Snapshot NIR hyperspectral imaging for blood sO₂ estimation (*J. Biomed. Opt.* 31(12):126001, 2026; PubMed 43122305; 5-algorithm comparison incl. DL, <100 ms integration — tissue/whole-blood, not venous-specific; first logged 2026-12-09); SPIE LBIS 2026 whole-blood diffuse-reflectance HSI algorithm comparison (Bryarly et al., 10.1117/12.3081303 / PubMed 42936577, PMC13699330); brain-tissue HSI monitoring perspective (arXiv:2603.21732); Feasibility of continuous microvascular tissue-oxygenation monitoring with discrete optical semiconductor devices (first logged 2026-11-22); Hybrid-Net DL-qPA fluence-free oxygenation (arXiv:2512.15394 / PubMed 41990476); blood-mimicking dye phantoms for PA oximetry accuracy (ScienceDirect S2213597926000017, *Photoacoustics* 2026); sulfate phantoms to mimic NIR PA whole-blood response (arXiv:2512.01458 / *Applied Optics* 65(6):1974); diffusion-corrected Beer-Lambert vis-OCT for retinal vessels (10.1007/s11517-026-03563-7); ULM+PA planar-matrix-array 3D perfusion+oxygenation (arXiv:2608.19823, Davenet et al.); 3D-PAULM (bioRxiv/npj 2026); HSI porcine gracilis-flap arterial-vs-venous malperfusion (10.1007/s10006-026-01684-9, PubMed 43193691); HSI kidney-malperfusion/venous-congestion porcine model (MDPI Electronics 14(17):3439, 2025).

---

## §2.NEW — Genuinely new to corpus this run (method/tissue-level; honestly scored below anchors)

> ⚠️ Both are **[snippet-verified only — source page NOT fetched this run]**. Neither is true intravascular venous SvO₂; they are logged for the ledger, not to displace the venous anchors above.

### 2.NEW-1 — ⭐ NEW — Advances in Photoacoustic Imaging Reconstruction and Quantitative Analysis (quantitative-PA review)
- **Authors / Venue / Link:** Wang et al., 2026, *Visual Computing for Industry, Biomedicine, and Art* (Springer), February 2026 (DOI not resolvable this run; PolyU research-output listing). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **4.5/10** — a review of PA image reconstruction and quantitative analysis, explicitly covering PA's ability to "precisely measure hemoglobin concentration, oxygen saturation, and other physiological biomarkers." Methods/review, not venous-specific and not a new measurement.
- **Novelty:** Consolidates the state of quantitative PA oximetry (the sub-field that §2.1/§2.2 advance); useful as an up-to-date secondary source rather than a primary result.
- **Integration insight:** Context/orientation for the quantitative-PA problem (fluence correction, unmixing) that gates true-venous PA oximetry; good for framing why APM+ (§2.2) matters, but adds no venous-specific data.

### 2.NEW-2 — ⭐ NEW — A Multimodal Hyperspectral and Laser Speckle Imaging Platform for Simultaneous Monitoring of Spinal Cord Oxygenation, Perfusion and Metabolism
- **Venue / Link:** 2026, arXiv:2610.07951 (Oct 2026). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **3.5/10** — HSI (oxygenation) + laser-speckle (perfusion) platform for spinal-cord **tissue** StO₂/metabolism; preclinical, tissue-level, not intravascular venous SvO₂.
- **Novelty:** Simultaneous co-registered oxygenation + perfusion + metabolic readout on one optical platform — an instrumentation/multimodality advance.
- **Integration insight:** Reinforces the general value of combining an oxygenation modality with a flow modality (cf. ULM+PA, PACT flow §2.3), but surface/tissue StO₂ cannot isolate venous blood; venous relevance is indirect.

---

## Cross-topic synthesis

1. **Another restricted-network run — metadata is provisional.** As on 2026-12-18, the session could not reach any publisher/preprint host (`WebFetch`/`curl` blocked; only `WebSearch` worked), so **nothing could be re-fetched or independently metadata-verified** this run. New-item metadata should be re-confirmed once the scholarly hosts in the caveat are allowed. One concrete gain despite the block: a resolvable DOI for the §1.1 EMBC jugular SvO₂/OER paper (10.1109/embc58623.2025.11254941).

2. **Topic 1 remains genuinely sparse.** No new non-invasive venous-specific paper appeared; the true-venous frontier is still the same handful of jugular/sternal/CRRT/capnodynamic efforts, none regulatory-cleared, most with wide limits of agreement vs PA-catheter reference. This is the honest state, not a scanning gap — commercial wearables remain arterial-SpO₂ (or tissue-StO₂) only.

3. **The tissue-vs-vessel divide persists, and today's new items sit on the tissue side.** Both new Topic-2 items (a quantitative-PA review and a spinal-cord HSI+laser-speckle platform) concern tissue-level StO₂/method, not venous blood. This keeps the burden on **vessel-resolved** modalities: PA of the IJV (§2.1) and vis-OCT retinal oximetry (§2.4/§2.5) remain the only approaches demonstrating true intravascular venous sO₂ in humans.

4. **Convergent anatomical targets stay the most actionable opportunity.** Topic 1's strongest device (§1.1 continuous IJV SvO₂, now DOI-resolved) and Topic 2's anchor (§2.1 PA of IJV) share the internal jugular vein, making cross-modality human validation unusually tractable — the single clearest integration opportunity in the corpus. APM+'s (§2.2) explicit mention of carotid–IJV as a future target aligns the two directly.

5. **Fluence/spectral-coloring correction is still the shared enabler.** APM+ (§2.2) in PA and ADS-vis-OCT spectral-contaminant removal (§2.4) solve the same problem in two modalities; today's new quantitative-PA review (§2.NEW-1) is a useful secondary map of exactly this sub-field. Progress on either transfers conceptually and is the main lever for turning qualitative venous contrast into quantitative SvO₂.

---

*Generated 2026-12-20. Metadata this run is snippet-verified only (WebFetch/curl to all scholarly hosts blocked by session network policy — arxiv.org and pubmed.ncbi.nlm.nih.gov both ENOTFOUND); corpus de-duplication was performed against on-disk prior scan files and is reliable.*
