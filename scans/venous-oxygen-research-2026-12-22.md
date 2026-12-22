# Venous Blood Oxygen Research Scan — 2026-12-22

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous O₂); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic, NIRS, diffuse optical, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Ranking criterion:** relevance to **non-invasive VENOUS** (not arterial) blood oxygen. Tissue-level oxygenation (StO₂ / VO₂) is flagged as such wherever it is not true intravascular SvO₂.

---

## ⚠️ Run-condition caveat — READ FIRST

**This session's network policy again blocked outbound HTTPS to every scholarly host.** `WebSearch` worked normally, but `WebFetch` returned `ENOTFOUND` / host-not-allowed for `arxiv.org`, `pmc.ncbi.nlm.nih.gov`, and `doi.org` — the same pattern as the 2026-12-18 and 2026-12-21 runs. Testing stopped after three representative hosts failed identically.

Consequence: **no source page could be opened and re-read this run.** All titles, authors, years, venues, DOIs and numeric results below are taken from **WebSearch result snippets only** and/or **carried forward from prior dated scan files on disk**, and are marked **[snippet-verified only — source page NOT fetched this run]**. Corpus de-duplication (cross-checking against prior dated scans on disk) is solid; new-item metadata is provisional.

*To restore full verification on future runs, the session's network settings need to allow at least: `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `link.springer.com`, `doi.org`, `opg.optica.org`, `onlinelibrary.wiley.com`, `www.degruyterbrill.com`, `thieme-connect.com`, `reference-global.com`.*

---

## Honest state of the field this run

- **One genuinely new item surfaced today**, and it is a **narrative review**, not primary venous-oximetry research: a 2026 *Journal of Critical Care Medicine* review of cerebral-oxygenation monitoring (§1.1 below) that covers jugular bulb oximetry (SjvO₂) and non-invasive cerebral NIRS. It is venous-adjacent and worth logging, but it does not displace any true-venous anchor.
- Across ~11 targeted WebSearches (venous SvO₂/ScvO₂ jugular optical sensing; photoacoustic venous oximetry incl. IJV and deep-vein; vis-OCT retinal venous oximetry; non-invasive ScvO₂ via diffuse optical/NIRS; hyperspectral flap/venous-congestion; SFDI/wearable venous oxygenation; and a broad "December 2026" extended search), **every other relevant hit was an item already in the corpus** — Sastry 2026 APM+, Zhang 2023 PA vector tomography, Garcia-Uribe 2023 IJV photoacoustics, Hill 2024 jugular optical sensing, the CANVOS IJV trial, Mespere VO100, ADS-vis-OCT, the SFDI hemoglobin-dynamics paper (PubMed 41824643), the FetalSenseM V2 wearable NIRS (logged 2026-11-21), and the HSI flap-monitoring meta-analysis.
- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** sparse as ever. The strongest items remain the standing jugular/sternal/NIRS anchors; no new true-venous primary publication appeared in the window. No arterial-SpO₂ padding added.
- **Topic 2 (optical imaging):** the top 5 remain the standing true-venous-relevant imaging anchors (PA of the IJV, APM+ PA, PACT intravascular flow, ADS-vis-OCT, dynamic-scattering vis-OCT). No new imaging paper displaced them.

This is the honest state of a low-volume niche on a single calendar day. Genuinely novel non-invasive *venous* work publishes at low volume, so the ranked lists below are standing anchors (all previously surfaced) plus the one new review, with honest relevance scores.

---

# TOPIC 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*One new item this run (§1.1, a review). The remaining four are standing anchors, all previously surfaced; re-confirmed this run against corpus files and WebSearch snippets only (source pages could not be fetched — see caveat).*

### 1.1 — Current Strategies of Cerebral Oxygenation Monitoring in General Intensive Care Units *(NEW this run — narrative review; venous-adjacent)*
- **Authors:** (not resolvable from snippet this run — source page blocked).
- **Year / Venue:** 2026, *Journal of Critical Care Medicine*, pp. 498–511, published 2026-10-30; doi:10.62838/jccm-2026-0030 (reference-global.com). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **6/10** — a review, not primary data, but directly discusses the two venous-relevant cerebral modalities: **jugular bulb oximetry (SjvO₂)**, which reflects global cerebral venous oxygen extraction (traditionally invasive via retrograde catheter), and **near-infrared spectroscopy (NIRS)**, framed as the non-invasive regional-trend monitor whose signal is venous-weighted. Also covers invasive brain-tissue oxygen tension (PbtO₂, high-risk <25 mmHg) as the comparator.
- **Novelty:** Consolidates the physiological rationale linking non-invasive cerebral NIRS trends to global cerebral venous oxygen extraction, and argues for multimodal neuromonitoring to catch hypoxia early; per the repository record the literature search spanned Jan 2010–Jan 2025.
- **Integration insight:** Useful framing for the one well-established *non-invasive, venous-weighted* optical signal already in routine ICU use (cerebral NIRS). It sharpens the distinction this corpus keeps drawing: cerebral rSO₂ is predominantly venous but **regional and tissue-averaged**, whereas the true-venous frontier (§1.2–§1.5, §2.1) targets a named vessel. A reference for clinical-acceptability expectations that vessel-resolved methods must exceed.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced; re-confirmed via WebSearch snippet)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty.
- **Year / Venue:** 2024, *Current Directions in Biomedical Engineering* (De Gruyter), doi:10.1515/cdbme-2024-2072 (open access). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — pulse-oximeter-like optical sensor at the (external) jugular vein for continuous non-invasive SvO₂. Snippet re-confirms the authors' framing that, at writing, no commercial device offered a continuous non-invasive SvO₂ estimate.
- **Novelty:** Small proof-of-concept with estimates in the healthy venous range; a prior corpus note records a strong calibration (r²≈0.95) against measured SvO₂ in related work by the same group.
- **Integration insight:** Optical, surface, continuous, true-venous target — the most direct NIRS-class analogue to the photoacoustic jugular approach (§2.1); a natural low-cost screening companion to imaging methods.

### 1.3 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein (CANVOS device line) *(previously surfaced — flagship true-venous device; re-confirmed vs corpus/snippet)*
- **Authors:** (as logged in corpus) — research group developing continuous jugular SvO₂ / oxygen-extraction estimation.
- **Year / Venue:** 2024–2025 (per prior scans). The CANVOS ICU validation trial (ANZCTR ACTRN12625000866404) is the clinical-translation vehicle; registry re-confirmed this run (flexible non-invasive optical sensor over the IJV, worn up to 24 h, validated against blood-gas analysis; no results posted).
- **Relevance:** **9.5/10** — directly targets true intravascular venous saturation (IJV) non-invasively, plus oxygen-extraction ratio (O₂ER).
- **Novelty:** The field's clearest attempt at *continuous* non-invasive true-venous saturation at a central-adjacent vessel, moving beyond single-point estimates toward OER.
- **Integration insight:** Remains the Topic-1 reference point against which optical-imaging approaches (Topic 2) should be benchmarked — same anatomical target (IJV) as the photoacoustic jugular anchor (§2.1), enabling cross-modality comparison.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed vs corpus/snippet)*
- **Year / Venue:** device/method literature + ongoing trials (ClinicalTrials.gov NCT04778150 liver-transplant SjvO₂; NCT04624009 critically ill — jugular SjvO₂ by NIRS as ScvO₂ surrogate, VO100 device; the broader program includes NCT06004466 noninvasive internal jugular venous oximetry). No posted results found this run.
- **Relevance:** **7.5/10** — commercial jugular-NIRS aimed at ScvO₂ surrogacy; the nearest-to-translation true-venous optical device.
- **Novelty:** Commercialization pathway; trials specifically test jugular-venous saturation as a stand-in for ScvO₂/SvO₂.
- **Integration insight:** Benchmark for clinical acceptability thresholds any imaging method must beat; the trials define the reference comparators (ScvO₂, SvO₂) imaging work should adopt.

### 1.5 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced — full journal version noted 2026-12-15; re-confirmed via snippet)*
- **Year / Venue:** 2026, *Medical & Biological Engineering & Computing* (Springer), doi:10.1007/s11517-026-03648-3. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — derives a non-invasive sternal saturation from PPG of intramedullary blood flow, calibrated against pulmonary-artery SvO₂; authors frame it as supporting further technical development, not clinical use yet.
- **Novelty:** Unusual anatomical site (sternum/intramedullary) for a surface optical SvO₂ surrogate.
- **Integration insight:** Expands the menu of surface sites beyond jugular/finger; relevant to where an optical-imaging probe might be placed for central-venous representativeness.

**Also standing in corpus (Topic 1, unchanged):** NIRS for mixed-venous SvO₂ + cardiac output in off-pump CABG (prospective observational, first logged 2026-09-08); continuous IJV reflectance-oximetry neck sensor; sublingual-vein NIRS ScvO₂ (*Technology and Health Care*, 2022, thc202793); jugular transcutaneous NIRS in pediatric congenital cardiac surgery (PMC7491293, 2020); mixed-venous tracking via cerebral NIRS oximetry (PMC10709586, 2023, retrospective); thenar StO₂ as ScvO₂ surrogate (NCT02476630); multi-channel NIRS for IJV saturation change (Optics Letters, 2024); respiration-locked NIRS vs invasive central-venous reference (Yodh group); artificial-venous-pulse / venous-blood-volume-modulation oximetry (Loughborough thesis; *Physiological Measurement* 28(8):012, 2007, PubMed 17664681); light-absorption cuff-stimulation venous method (*BioMedical Eng. Online* 2016, 10.1186/s12938-016-0208-8, RMSE 5.31, r 0.72); hepatic regional-to-venous saturation correlation (NCT01891188). *(All older than the window; carried for the site/method map.)*

---

# TOPIC 2 — Optical imaging techniques for non-invasive venous blood oxygen

*Top 5 = the standing true-venous-relevant imaging anchors (all previously surfaced). No new imaging paper this run.*

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed via snippet)*
- **Authors / Year / Venue / Link:** Garcia-Uribe et al., 2023, arXiv:2303.10775 (+ Caltech/WUSTL records; related SPIE 2014 precursor 2014SPIE.8943E..1MG). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — dual-wavelength PAT+US images the IJV and estimates s_ijvO₂ ≈ 72 ± 7% in 7 healthy volunteers (a related SPIE PA/US report by Nam et al. gives carotid 93.0±3.5% vs IJV 71.3±6.4%). True intravascular venous saturation, central-adjacent vessel; authors propose extension to hepatic/femoral/renal veins.
- **Novelty:** Demonstrated depth-resolved, vessel-specific venous oximetry in humans at a clinically meaningful site.
- **Integration insight:** The direct imaging counterpart to Topic-1 §1.2/§1.3 — same IJV target, enabling head-to-head cross-modality validation.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+) *(previously surfaced; re-confirmed via snippet)*
- **Authors / Venue:** Sastry et al., 2026, *Advanced Science* (received 5 Jan 2026), doi:10.1002/advs.76366 (PubMed 42397001; Caltech coilab PDF). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9/10** — estimates venous sO₂ in radial artery–vein pairs in 8 healthy adults; APM+ uses the fact that healthy arterial sO₂ >95% as an in-vivo fluence calibrator, giving a tighter venous sO₂ estimate (median ≈72%) than the traditional LUM method. Snippet this run also notes the earlier arterial-only approach is less accurate for darker skin. *(Exact LUM/APM+ figures vary across snippet versions — treat cautiously; forearm, not deep-vein.)*
- **Novelty:** In-vivo fluence calibration from the arterial prior, tightening deep-tissue venous estimates.
- **Integration insight:** Addresses the central spectral-coloring/fluence problem that limits quantitative venous PA oximetry at depth — a methodological enabler for §2.1-style work.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed vs corpus)*
- **Year / Venue:** 2024, *Biomedical Optics Express* 15(5):2741 (opg.optica.org). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8/10** — PACT visualizes transient oxygenation variations inside human veins during fist-clenching; intravascular, venous-inclusive.
- **Novelty:** Exploits oxygenation heterogeneity as endogenous contrast for intravascular flow/oxygen mapping.
- **Integration insight:** Links venous oxygenation to dynamic hemodynamics — relevant to OER-style endpoints (§1.3). Related anchor: Zhang et al., *Nature Biomed. Eng.*, 2023 — photoacoustic vector tomography quantifying hemodynamics in veins >5 mm deep in hands/arms.

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed vs corpus/snippet)*
- **Authors / Year / Venue:** Rubinoff et al., 2023, *Communications Medicine* (Nature), s43856-023-00288-8. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.5/10** — depth-resolved retinal arterial AND venous sO₂; adaptively removes vessel-specific spectral contaminants (≤2.5% repeatability across 125 vessels in 18 participants; healthy arterial/venous ≈95%/72%).
- **Novelty:** Removes spectral contaminants that previously limited human vis-OCT venous reliability.
- **Integration insight:** Most mature vessel-resolved *venous* optical oximetry in humans; its decoloring strategy is conceptually transferable to PA (cf. §2.2).

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed vs corpus)*
- **Relevance:** **7/10** — pixel-wise retinal sO₂ (arteries + veins) via dynamic multiple-scattering contrast.
- **Novelty:** Turns a confound (multiple scattering) into oximetric signal; finer spatial resolution than vessel-averaged methods.
- **Integration insight:** Pushes vis-OCT toward capillary/venule-level venous mapping — complements §2.4.

**Also standing in corpus (Topic 2, unchanged):** Hybrid-Net / DL quantitative-PA fluence-free oxygenation (arXiv:2512.15394, Dec 2025; PubMed 41990476); SFDI vascular-occlusion-test tissue-hemoglobin-dynamics (PubMed 41824643, *J. Vascular Research* 63(4):255, Karger — StO₂, higher O₂ extraction in microvascular ROIs); feasibility of continuous microvascular tissue-oxygenation monitoring with discrete optical semiconductor devices (first logged 2026-11-22); FetalSenseM V2 wearable multi-wavelength NIRS placental oximetry (arXiv:2610.06091, logged 2026-11-21); blood-mimicking dye phantoms for PA oximetry accuracy; diffusion-corrected Beer-Lambert vis-OCT for retinal vessels (10.1007/s11517-026-03563-7); ULM+PA planar-matrix-array 3D perfusion+oxygenation (arXiv:2608.19823, Davenet et al., Aug 2026 — in vitro, 60–95% sO₂ at 5 wavelengths); 3D-PAULM (bioRxiv/npj 2026); SPIE 2026 whole-blood diffuse-reflectance HSI algorithm comparison (10.1117/12.3081303, logged 2026-12-09); Next-Generation Flap Monitoring HSI systematic review/meta-analysis (Thieme *Arch. Plast. Surg.*, 10.1055/a-2660-4344 / PMC12858309, Jan 2026 — HSI/NIRS differentiate venous congestion from arterial occlusion; tissue StO₂); HSI kidney-malperfusion/venous-congestion porcine model (MDPI Electronics 14(17):3439, 2025); multi-channel tissue-oxygenation comparison SFDI vs TcPO₂ vs PPG (Sci. Rep. 10.1038/s41598-025-15767-2, 2025); multi-modal DOSI venous sO₂ on thenar (*J. Biomed. Opt.*); frequency-domain DOS non-invasive SvO₂ feasibility (BU thesis, 2021); SFDI skin-flap/forearm occlusion StO₂ (first-in-human pilot); porcine gracilis-flap HSI arterial-vs-venous malperfusion (10.1007/s10006-026-01684-9, PubMed 43193691); AIUM 2026 point-of-care PA deep-tissue oxygenation abstract (10.1002/jum.18_70556); PA muscle-oxygenation biomarker in sickle-cell mice (Morin et al., 10.1007/s11307-026-02095-8, PubMed 41811585).

---

## Cross-topic synthesis

1. **A quiet, network-restricted run with one new (review-grade) item.** The session reached WebSearch but no publisher host, so **nothing could be re-fetched or independently metadata-verified** — identical to 2026-12-18 and 2026-12-21. The single new corpus addition is a 2026 *Journal of Critical Care Medicine* narrative review of cerebral-oxygenation monitoring (§1.1); every other relevant hit was already logged. Treat this as an honest low-volume stretch, not a scanning gap. (Fix for verification: allow the scholarly hosts in the caveat.)

2. **The new review sharpens the central distinction.** Cerebral NIRS — the one non-invasive, venous-weighted optical signal in routine ICU use — is **regional and tissue-averaged**, not a named-vessel measurement. The review's treatment of jugular bulb oximetry (SjvO₂, venous but invasive) and NIRS underscores why the true-venous frontier still rests on vessel-resolved methods (§2.1, §2.4) and dedicated jugular optical sensors (§1.2–§1.4).

3. **Topic 1 remains genuinely sparse.** The true-venous frontier is still the same handful of jugular/sternal/NIRS efforts (§1.2–§1.5), none regulatory-cleared, most with wide limits of agreement vs the PA-catheter reference. Commercial wearables remain arterial-SpO₂ only; there is no cleared continuous non-invasive SvO₂/ScvO₂ product.

4. **The methodological divide holds.** Surface **tissue** StO₂ (HSI, bulk NIRS, SFDI, muscle PA) responds to venous events but cannot isolate venous blood. **Vessel-resolved** modalities therefore carry the venous-specific burden: PA of the IJV (§2.1) and vis-OCT retinal oximetry (§2.4/§2.5) remain the only methods demonstrating true intravascular venous sO₂ in humans.

5. **Convergent anatomical targets stay the most actionable opportunity.** Topic 1's strongest device (§1.3 continuous IJV SvO₂, with the CANVOS ICU trial as its validation vehicle) and Topic 2's anchor (§2.1 PA of the IJV) share the internal jugular vein — making cross-modality human validation unusually tractable.

6. **Fluence/spectral-coloring correction remains the shared enabler.** APM+'s arterial-prior fluence calibration (§2.2) and ADS-vis-OCT's spectral-contaminant removal (§2.4) solve the same problem in two modalities; progress on either transfers conceptually and is the main lever for turning qualitative venous contrast into quantitative SvO₂.

---

*Generated 2026-12-22. One new item surfaced this run — a 2026 JCCM cerebral-oxygenation review (§1.1, review-grade, venous-adjacent); all other ranked entries are standing corpus anchors with honest relevance scores. Metadata is snippet-verified only (WebFetch to all scholarly hosts blocked by session network policy — arxiv.org, pmc.ncbi.nlm.nih.gov, doi.org all returned ENOTFOUND); corpus de-duplication was performed against on-disk prior scan files and is reliable.*
