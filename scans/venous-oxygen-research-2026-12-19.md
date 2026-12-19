# Venous Blood Oxygen Research Scan — 2026-12-19

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous O₂); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic, NIRS, diffuse optical, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Ranking criterion:** relevance to **non-invasive VENOUS** (not arterial) blood oxygen. Tissue-level oxygenation (StO₂ / VO₂) is flagged as such wherever it is not true intravascular SvO₂.

---

## ⚠️ Run-condition caveat — READ FIRST

**This session's network policy again blocked outbound HTTPS to every scholarly host.** `WebFetch`/DNS returned `getaddrinfo ENOTFOUND` for `arxiv.org`, `pmc.ncbi.nlm.nih.gov` and `www.spiedigitallibrary.org` this run; on the strength of that pattern I did not keep probing the other publishers, which have failed identically on recent runs (PubMed, Springer/`link.springer.com`, Wiley/`doi.org`, Optica/`opg.optica.org`, ScienceDirect, De Gruyter). **`WebSearch` worked; `WebFetch` and direct fetch did not.**

Consequence: **no source page could be opened and re-read this run.** All titles, authors, years, venues, DOIs and numeric results below are taken from **WebSearch result snippets only** and are marked **[snippet-verified only — source page NOT fetched this run]**. Items already in the corpus were additionally cross-checked against prior dated scan files on disk (that part of the verification is solid); genuinely new items could not be opened to confirm their metadata and must be treated as **provisional**.

*To restore full verification on future runs, the session's network settings need to allow at least: `pubmed.ncbi.nlm.nih.gov`, `pmc.ncbi.nlm.nih.gov`, `arxiv.org`, `link.springer.com`, `doi.org`, `opg.optica.org`, `onlinelibrary.wiley.com`, `www.spiedigitallibrary.org`, `www.sciencedirect.com`, `www.degruyterbrill.com`.*

---

## Honest state of the field this run

- **Topic 1 (non-invasive venous SvO₂/ScvO₂):** **No genuinely new venous-specific publication surfaced today.** The strongest items remain the standing anchors already in the corpus (jugular IJV device, jugular optical sensing, sternal PPG, Mespere VO100 jugular NIRS, off-pump-CABG NIRS). The one *fresh* signal is a **trial registration, not a paper** — the capnodynamic non-invasive SvO₂ study **CAPNO-SVO2 (NCT06632197)** — logged below as a pipeline watch item, not ranked. True non-invasive *venous* work continues to publish at very low volume. **Topic 1 has NOT been padded with arterial SpO₂ work.**
- **Topic 2 (optical imaging):** **Several genuinely new items surfaced, but every one is tissue-level StO₂, in-vitro whole-blood, or a phantom/algorithm study — none is true intravascular SvO₂.** Accordingly none displaces the established true-venous anchors. They are logged in a clearly-marked "New to corpus this run" subsection with honest (lower) venous-relevance scores. The in-vitro whole-blood HSI items are included because the whole-blood sO₂ problem they solve spans the venous range (40–80%) and the technique is directly transferable to venous blood — this is stated per item.

---

# TOPIC 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

*No new venous-specific publication today. The top 5 are the standing anchors, all previously surfaced; re-confirmed this run against corpus files and WebSearch snippets only (source pages could not be fetched — see caveat).*

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; re-confirmed via snippet + corpus this run)*
- **Authors:** research group developing continuous jugular SvO₂ / oxygen-extraction estimation (full list carried from corpus).
- **Year / Venue:** EMBC 2025 (IEEE EMBS). PubMed PMID 41335695; doi:10.1109/embc58623.2025.11254941. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — directly targets true intravascular venous saturation (IJV) non-invasively, plus oxygen-extraction ratio (OER).
- **Novelty:** The field's clearest attempt at *continuous* non-invasive true-venous saturation at a central-adjacent vessel, extending beyond single-point estimates toward OER.
- **Integration insight:** Remains the Topic-1 reference point against which optical-imaging approaches (Topic 2) should be benchmarked — same anatomical target (IJV) as the photoacoustic jugular anchor (§2.1), enabling direct cross-modality comparison.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced — first logged 2026-12-15; re-confirmed via snippet)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty.
- **Year / Venue:** 2024, *Current Directions in Biomedical Engineering* (De Gruyter), doi:10.1515/cdbme-2024-2072 (open access). ResearchGate publication 387159780 confirms the title/authors. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.0/10** — non-invasive optical estimation of SvO₂ at the jugular vein; pulse-sensing array approach.
- **Novelty:** Flexible sensor array on the IJV estimating SvO₂; snippet notes validation to date is a small (≈6) healthy-adult cohort, with larger blood-gas-referenced validation still needed.
- **Integration insight:** A lower-cost optical-sensing route to the same IJV target as §1.1 and §2.1; the explicit "needs larger blood-gas comparison" caveat defines the validation bar any optical-imaging method must clear.

### 1.3 — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced — full journal version noted 2026-12-15; re-confirmed via snippet)*
- **Authors:** (as logged in corpus).
- **Year / Venue:** 2026, *Medical & Biological Engineering & Computing* (Springer), doi:10.1007/s11517-026-03648-3. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8.0/10** — proof-of-concept non-invasive tracking of *mixed* venous saturation (SvO₂) trends from a sternal PPG site, calibrated against pulmonary-artery SvO₂.
- **Novelty:** Peer-reviewed journal version of the sternal-PPG proof of concept; a feasibility study, not a validated monitor.
- **Integration insight:** Demonstrates a venous signal recoverable from a conventional PPG site — a cheap wearable-adjacent path complementary to the imaging-heavy Topic-2 approaches; informs the calibration-against-PAC question shared with §1.1.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial NIRS device; re-confirmed vs corpus + snippet)*
- **Authors:** (as logged in corpus).
- **Year / Venue:** 2023, *Journal of Cardiothoracic and Vascular Anesthesia* (ScienceDirect, S1053077023007826). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8.0/10** — external-jugular NIRS estimate of ScvO₂ in critically ill adults; the most clinically-tested non-invasive central-venous device.
- **Novelty:** Reports ScvO₂ can be estimated reasonably by continuous jugular NIRS; positioned as a noninvasive alternative for continuous ScvO₂ assessment.
- **Integration insight:** The commercial benchmark for non-invasive ScvO₂; its agreement limits are the real-world bar for any optical-imaging claim. A related confirmatory NIRS trial (SjvO₂, NCT04624009) remains unpublished.

### 1.5 — NIRS for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed vs corpus)*
- **Authors:** (as logged in corpus).
- **Year / Venue:** 2026 (prospective observational), venue per prior scans. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.5/10** — NIRS-based SvO₂ and cardiac-output estimation in a surgical cohort.
- **Novelty:** Couples non-invasive SvO₂ estimation with a hemodynamic output (CO) in a prospective design.
- **Integration insight:** Reinforces NIRS as the dominant clinically-tested non-invasive venous modality; a comparator for the imaging approaches and for the §1.4 device.

> **Pipeline watch (not ranked — registration only):** **CAPNO-SVO2 — Non-invasive Monitoring of Mixed Venous Oxygen Saturation Using the Capnodynamic Method in Adults, ClinicalTrials.gov NCT06632197.** A capnodynamic (CO₂-rebreathing) route to non-invasive SvO₂ — a *non-optical* method, included here only as a signal of where the venous field is heading. Status per snippet: not-yet-recruiting / last updated Oct 2024; **no results yet**. **[snippet-verified only.]**

**Topic 1 verdict:** genuinely novel true-venous optical work remains sparse. Five honest anchors above; no padding. The only fresh 2026 signal is a trial registration, not a publication.

---

# TOPIC 2 — Optical imaging techniques for non-invasive venous blood oxygen

*Top 5 are the established true-venous / near-venous imaging anchors, all previously surfaced. The genuinely new items that surfaced this run are tissue-level, in-vitro, or phantom studies — none is true intravascular SvO₂, so none enters the ranked top 5. They are logged honestly below the anchors.*

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed via snippet)*
- **Authors:** (Garcia-Uribe lineage group; full list carried from corpus).
- **Year / Venue:** 2023 preprint (arXiv:2303.10775); dual-wavelength PA + ultrasound. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.5/10** — true intravascular venous (IJV) saturation, non-invasive, imaging-based. Snippet reconfirms sijvO₂ ≈ 72 ± 7% in 7 healthy volunteers.
- **Novelty:** Real-time dual-wavelength PA/US system localizing the IJV and reading its saturation — the closest imaging analogue to a venous blood draw.
- **Integration insight:** The modality cornerstone for Topic 2; shares the IJV target with §1.1/§1.2, making it the natural cross-validation partner. Its fluence-limited accuracy is exactly what the APM+ line (§2.2) and the new PA-quantification work (§2.NEW-3) try to fix.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced; re-confirmed via snippet — DOI live)*
- **Authors:** Sastry et al. (Caltech coilab).
- **Year / Venue:** 2026, *Advanced Science* (Wiley), doi:10.1002/advs.76366. coilab PDF (Sastry-2026-AdvancedScience.pdf). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **9.3/10** — explicitly non-invasive **venous** sO₂ in human radial artery–vein pairs through deep tissue. Snippet: median venous sO₂ 72.3% (IQR 8.9%) with APM+ vs a more variable 75.2% with the traditional linear-unmixing (LUM) method; single-volunteer venous estimate corrected from an implausible 98.5% (LUM) to 69.2% (APM+); validated ex vivo through up to 1.5 cm of tissue.
- **Novelty:** Uses the *arterial* sO₂ as an internal fluence reference to recover nearby venous sO₂ — turning arterial-only methods into venous-capable ones (requires prior knowledge of arterial sO₂).
- **Integration insight:** The most important methodological lever in Topic 2 — it directly attacks the deep-tissue fluence problem that caps §2.1; the "arterial-as-reference" trick is precisely why arterial SpO₂ technique transfers to venous. Complements the fluence/SNR corrections in §2.NEW-3.

### 2.3 — Oxygenation Heterogeneity Facilitates Spatiotemporal Flow-Pattern Visualization Inside Human Blood Vessels Using PACT *(previously surfaced; re-confirmed vs corpus)*
- **Authors:** (as logged in corpus).
- **Year / Venue:** per prior scans (PACT, human). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8.5/10** — intravascular oxygenation imaging in human vessels (incl. veins) via photoacoustic computed tomography.
- **Novelty:** Exploits intravascular oxygenation heterogeneity to visualize flow patterns — a venous-compatible, label-free intravascular readout.
- **Integration insight:** Adds a spatiotemporal/flow dimension to the static saturation anchors; informs how venous saturation varies within a vessel lumen, relevant to §2.2's within-vessel fluence argument.

### 2.4 — Adaptive Spectroscopic Visible-Light OCT for Clinical Retinal Oximetry (ADS-vis-OCT) *(previously surfaced; re-confirmed via snippet)*
- **Authors:** (OHSU group; full list carried from corpus).
- **Year / Venue:** 2023, PubMed PMID 37095177; ResearchGate 370228350. **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **8.0/10** — measures sO₂ in **retinal veins** and arteries; snippet reconfirms repeatability SD 2.3% (veins) / 2.5% (small arteries).
- **Novelty:** Reduces spectral contamination for repeatable vein/artery sO₂ across vessel diameters in human eyes.
- **Integration insight:** The leading true-venous vis-OCT method; the retina is the one site where non-invasive *venous* oximetry is already near-clinical, a proving ground for spectroscopic venous techniques generally. Directly related to the new depth-gated/diffusion-correction vis-OCT work surfaced recently (§2.NEW-4).

### 2.5 — Harnessing Dynamic Multiple-Scattering for Pixel-Wise Retinal Oximetry in Visible-Light OCT *(previously surfaced — first logged 2026-11-14; re-confirmed vs corpus)*
- **Authors:** (as logged in corpus).
- **Year / Venue:** 2026 (per prior scans). **[snippet-verified only — source page NOT fetched this run]**
- **Relevance:** **7.8/10** — pixel-wise retinal (incl. venous) oximetry exploiting multiple scattering in vis-OCT.
- **Novelty:** Converts a confounder (multiple scattering) into signal for denser, pixel-wise sO₂ maps.
- **Integration insight:** Pushes vis-OCT venous oximetry from vessel-segment averages toward spatially resolved maps; methodologically adjacent to §2.4 and the new vis-OCT accelerations (§2.NEW-4).

#### New to corpus this run — NOT in the ranked top 5 (all tissue-level / in-vitro / phantom; honestly scored below the anchors)

### 2.NEW-1 — ⭐ NEW — Snapshot Near-Infrared Hyperspectral Imaging for Blood Oxygen Saturation Estimation
- **Authors:** not resolved from snippet — **UNVERIFIED**.
- **Year / Venue:** 2026, *Journal of Biomedical Optics* 31(12):126001, doi:10.1117/1.JBO.31.12.126001. **[snippet-verified only — source page NOT fetched this run; metadata provisional]**
- **Relevance:** **5.5/10** — **in-vitro whole blood**, not in-vivo venous. Included because it estimates *whole-blood* sO₂ across the full 40–100% range (i.e., spanning the venous 60–80% band) with a 16-band NIR snapshot camera; the deep-learning method reports error ≈ 4.0 ± 3.7 percentage points.
- **Novelty:** Single-snapshot NIR HSI + DL for whole-blood sO₂ without scanning — attractive for real-time venous readout if moved in vivo.
- **Integration insight:** Technique is directly transferable to venous blood: snapshot acquisition sidesteps the motion problems that plague multi-wavelength venous imaging; its venous-range accuracy is the number to beat before any in-vivo venous claim. Not a venous measurement today — hence the honest mid score.

### 2.NEW-2 — ⭐ NEW — Algorithm Comparison for Oxygen Saturation Estimation in Whole Blood Using Diffuse Reflectance Hyperspectral Imaging
- **Authors:** not resolved from snippet — **UNVERIFIED**.
- **Year / Venue:** 2026, *Proc. SPIE* 13863, doi:10.1117/12.3081303 (conference proceeding). **[snippet-verified only — source page NOT fetched this run; metadata provisional]**
- **Relevance:** **4.5/10** — **in-vitro whole blood**, diffuse-reflectance HSI; algorithm benchmarking, not venous imaging.
- **Novelty:** Head-to-head comparison of sO₂-estimation algorithms on whole blood — useful methodological grounding for which unmixing/ML approach to port to venous HSI.
- **Integration insight:** Feeds the algorithm-selection question behind §2.NEW-1 and any venous HSI pipeline; whole-blood (vs tissue) target keeps it relevant to intravascular venous estimation despite being in-vitro.

### 2.NEW-3 — ⭐ NEW — Improved Quantification of Photoacoustic Biomarkers Through Residual-Based Noise Masking
- **Authors:** not resolved from snippet — **UNVERIFIED**.
- **Year / Venue:** 2026, PubMed PMID 42775068 / PMC13595085 (journal not resolved from snippet). **[snippet-verified only — source page NOT fetched this run; metadata provisional]**
- **Relevance:** **4.5/10** — **tissue-level PA quantification method**, not a venous sO₂ measurement. Snippet: accuracy limited by low SNR in deeper regions from fluence attenuation and heterogeneous absorber concentration — exactly the deep-vein PA problem.
- **Novelty:** Residual-based masking of noise-dominated (deep) voxels to reduce erroneous sO₂ quantification.
- **Integration insight:** A general-purpose fix for the same deep-tissue SNR/fluence failure mode that caps jugular/radial-vein PA (§2.1, §2.2); combinable with APM+ to tighten deep venous sO₂. Method-level, not a venous result.

### 2.NEW-4 — ⭐ NEW — Depth-Gated Fourier Transform to Accelerate Spectral Recovery in Visible-Light OCT Retinal Oximetry
- **Authors:** not resolved from snippet — **UNVERIFIED**.
- **Year / Venue:** 2026, PMC13029094 (journal not resolved from snippet). **[snippet-verified only — source page NOT fetched this run; metadata provisional]**
- **Relevance:** **5.0/10** — vis-OCT retinal oximetry (covers **retinal veins**) but a *speed/computation* advance, not a new venous measurement. Validated in a human eye per snippet.
- **Novelty:** Depth-gated Fourier transform cuts the computation for spectral extraction, a step toward real-time vis-OCT oximetry.
- **Integration insight:** Directly enabling for the §2.4/§2.5 vis-OCT venous line — real-time spectral recovery is a prerequisite for clinical venous retinal oximetry. Included for its clear venous-site applicability despite being a computational contribution.

### 2.NEW-5 — ⭐ NEW — A Multimodal Hyperspectral and Laser Speckle Imaging Platform for Simultaneous Monitoring of Spinal Cord Oxygenation, Perfusion and Metabolism
- **Authors:** Luca Giannoni (corresponding, UCL) + co-authors UNVERIFIED for this exact preprint; a closely related companion (arXiv:2601.15947) lists Junda Wang, Luca Giannoni, Ayse Gertrude Yenicelik, Eleni Giama, Frederic Lange, Kenneth J. Smith, Ilias Tachtsidis.
- **Year / Venue:** 2026, arXiv:2610.07951 (preprint). **[snippet-verified only — source page NOT fetched this run; arXiv blocked; metadata provisional]**
- **Relevance:** **3.5/10** — **tissue-level StO₂** (spinal cord), rat model; not intravascular venous. HSI + laser-speckle fusion.
- **Novelty:** Simultaneous oxygenation + perfusion + metabolism monitoring on one optical platform.
- **Integration insight:** Demonstrates multimodal HSI hardware that could, in principle, be retargeted to superficial veins; relevant as a platform/instrumentation reference, not as a venous result. Lowest score accordingly.

> Also seen (noted, not logged as entries): *Hyperspectral imaging solutions for brain tissue metabolic and haemodynamic monitoring: an updated perspective* (arXiv:2603.21732, review, tissue-level); *Sulfate phantoms to mimic NIR photoacoustic response of whole blood at selected oxygen saturations* (arXiv:2512.01458, phantom calibration spanning venous sO₂ range — useful for venous PA calibration but not a measurement). Both arXiv, unfetchable this run.

**Topic 2 verdict:** real movement this run, but entirely in enabling/adjacent work — in-vitro whole-blood HSI, PA/vis-OCT method and speed improvements, and multimodal tissue platforms. No new true-intravascular-venous imaging result; the five anchors stand.

---

## Cross-topic synthesis

1. **The venous field's rate-limiter is deep-tissue fluence, and 2026 work is converging on it from three sides.** APM+ (§2.2) uses arterial blood as an internal fluence reference; residual-based noise masking (§2.NEW-3) discards noise-dominated deep voxels; and the whole-blood HSI/algorithm studies (§2.NEW-1/2) nail down the spectral-unmixing accuracy in the exact 40–80% range that matters for veins. These are complementary layers of the same correction stack — the near-term win is combining them on the §2.1 jugular PA platform.

2. **The retina remains the only near-clinical non-invasive venous-oximetry site, and it is the methods testbed.** Vis-OCT (§2.4/§2.5) already resolves retinal *venous* sO₂ with ~2.3% repeatability; this run's depth-gated acceleration (§2.NEW-4) pushes it toward real time. Spectroscopic lessons proven in the retina (contamination suppression, multiple-scattering exploitation, fast spectral recovery) are the transferable currency for harder venous sites.

3. **Topic 1 and Topic 2 keep converging on the internal jugular vein as the shared target.** The IJV device (§1.1), jugular optical sensing (§1.2), jugular NIRS (§1.4) and jugular PA (§2.1) all aim at the same vessel — a rare chance for head-to-head cross-modality validation against the same blood-gas reference. The recurring gap across all of them is agreement limits versus blood-gas co-oximetry; none has yet cleared the substitution bar, which is where the pipeline capnodynamic trial (NCT06632197) and the unpublished NIRS trials will matter.

4. **Honest volume read:** genuinely novel *true-venous* work is again zero this run on Topic 1 and zero new true-intravascular-venous imaging on Topic 2. The activity is in enabling technique (fluence/SNR correction, in-vitro whole-blood HSI, faster vis-OCT, multimodal platforms). That is the normal cadence for this niche — real but incremental, and correctly scored below the anchors rather than padded into them.

---

### Verification status (this run)
- **Network:** `WebSearch` available; `WebFetch`/direct fetch **blocked** (DNS `ENOTFOUND`) for all scholarly hosts tested (arXiv, PMC, SPIE) — consistent with the identical block on 2026-12-18. **No source page fetched this run.**
- **All new-item metadata is snippet-only and provisional**; author lists for §2.NEW-1 through §2.NEW-4 could not be resolved and are marked UNVERIFIED.
- **Corpus cross-checks** (dedup against prior dated scans) are reliable; the top-5 anchors in each topic were matched against prior files on disk.
- **No duplicates introduced:** all five Topic-1 and five Topic-2 anchors are explicitly flagged as previously surfaced; only genuinely new items are placed in the "New to corpus this run" subsection.
