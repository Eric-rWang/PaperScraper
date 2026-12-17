# Venous Blood Oxygen — Non-Invasive Optical Monitoring: Daily Research Scan
**Date (UTC):** 2026-12-17
**Agent:** PaperScraper daily literature scan
**Topics:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (PA/PACT, NIRS, DOI/DOT, hyperspectral, vis-OCT, SFDI).

---

## Executive summary / honesty statement

- **No new-to-corpus *true-venous* item cleared the dedup check this run (previous scans 2026-12-13, 2026-12-15).** Every venous-specific identifier surfaced across ~13 searches (several extended) — IJV/EJV optical & photoacoustic oximetry, radial-vein PAT, sternal-PPG SvO₂, vis-OCT & hyperspectral retinal venous oximetry, SFDI forearm/retinal venous occlusion, CRRT extracorporeal sensing, wearable e-tattoo deep-neck hemodynamics — resolved to papers **already in corpus** (IJV EMBC-2025 flagship, Mespere VO100, OPCAB NIRS, arterio-venous-compliance method, ECC multi-optical sensing, Caltech IJV photoacoustic, APM+ radial-vein PAT, MOBILE omnidirectional PA, Saccadic-Phase SFDI retinal, hyperspectral-retina systems, POAG venous-oximetry meta-analysis, Optics-Letters IJV-DNN, CRRT Kidney-Week abstract).
- **Three genuinely new-to-corpus optical identifiers surfaced — all technique/tissue-level, none a new true-venous measurement.** They are logged with honest (modest) venous-relevance scores and do **not** displace the established venous anchors in the ranked fives:
  1. **AI-Enhanced High-Density NIRS Patch** (arXiv 2511.05612) — layer-resolved *cortical* StO₂, simulation/phantom only (Topic 1).
  2. **"From Trends to Waveforms" review of temporal methods in diffuse optical neuromonitoring** (J Appl Physiol 2026) — context/review (Topic 1). ⚠ metadata partially unverified.
  3. **Periocular SFDI optical-property mapping** (J Biomed Opt 2026, Durkin group) — SFDI metrology on periocular skin, not venous-specific (Topic 2).
- **Low-publication-volume niche, as repeatedly logged.** Genuinely novel non-invasive *venous* oxygen work appears at roughly one new-to-corpus item every few days; a run yielding only technique-adjacent new items is normal, not a scan failure. No padding with arterial-only SpO₂ papers.
- **Verification note:** page-level `WebFetch` was DNS-egress-blocked again this run — **every** direct fetch to publisher hosts (`arxiv.org`, `pubmed.ncbi.nlm.nih.gov`, `link.springer.com`, `doi.org`, `nature.com`, Optica, ScienceDirect, De Gruyter) returned `getaddrinfo ENOTFOUND`. All metadata below was verified **only against WebSearch result snippets**, not by loading source pages. Fields that could not be cross-confirmed this way are flagged **⚠ [metadata partially unverified]**. To page-confirm new items on future runs, those hosts need to be allow-listed in the session's network settings.

---

# Topic 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

Ranked by relevance to a **true, named-vein, non-invasive venous saturation** target. **No new-to-corpus item entered the ranked five this run** — the venous anchors carry forward, re-confirmed via independent search-index snippets.

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship true-venous device; re-confirmed)*
- **Authors:** IEEE EMBC 2025 author group (flexible IJV sensor-array team).
- **Year / Venue:** 2025 · **IEEE EMBC 2025** proceedings. IEEE Xplore doc 11254941; PubMed 41335695; DOI 10.1109/EMBC58623.2025.11254941.
- **Link:** https://doi.org/10.1109/embc58623.2025.11254941 · https://pubmed.ncbi.nlm.nih.gov/41335695/
- **Relevance:** **9.5/10.** True non-invasive venous saturation at a named deep vein (IJV), continuous, with an oxygen-extraction readout.
- **Novelty:** Flexible sensor array reads IJV pulsations to estimate venous saturation and the oxygen-extraction ratio non-invasively; tested in ~6 healthy adults. Larger validation and direct blood-gas comparison still pending.
- **Integration insights:** The yardstick for "non-invasive true SvO₂ at a named vein"; the surface-sensor counterpart of the §2.1 photoacoustic IJV line. Shared unsolved step — separating venous from arterial/tissue signal at depth — is attacked here by pulsation gating rather than spectral/acoustic vessel resolution.

### 1.2 — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins *(previously surfaced — first logged 2026-12-15; re-confirmed)*
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty (Canterbury group).
- **Year / Venue:** 2024 · *Current Directions in Biomedical Engineering* (De Gruyter); DOI 10.1515/cdbme-2024-2072.
- **Link:** https://doi.org/10.1515/cdbme-2024-2072 · https://www.degruyterbrill.com/document/doi/10.1515/cdbme-2024-2072/html
- **Relevance:** **8.5/10.** Pulse-oximeter-like optical probe aimed at continuous SvO₂ at the external jugular vein — a genuine venous target.
- **Novelty:** Proof-of-concept (3 subjects) that optically identifies the external-jugular-vein (EJV) waveform and returns an SvO₂ estimate within the healthy 60–90 % range. Same lineage as the arterio-venous-compliance method (§1.5) and a likely methodological precursor to the EMBC-2025 IJV flagship (§1.1).
- **Integration insights:** The explicit **optical (not photoacoustic) jugular-vein** route, bridging Topic 1 (clinical venous target) and Topic 2 (optical technique). Confirms a coherent program converging on the neck veins as the most accessible deep venous site.

### 1.3 — Near-Infrared Spectroscopy for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG: A Prospective Observational Study *(previously surfaced — first logged 2026-09-08; re-confirmed)*
- **Year / Venue:** 2026 · *Journal of Clinical Monitoring and Computing* (Springer); DOI 10.1007/s10877-026-01477-1; PubMed 42606675.
- **Link:** https://link.springer.com/article/10.1007/s10877-026-01477-1
- **Relevance:** **7.5/10.** Jugular/cerebral NIRS vs mixed venous saturation (SvO₂) in 25 adults during off-pump CABG.
- **Novelty:** After one-point calibration, calibrated cerebral oximetry over the IJV tracked SvO₂ with bias 0.8 % (LoA −7.8 to 9.4 %); jugular NIRS bias 2.0 % (LoA −14.9 to 18.9 %); accuracy varied with IJV depth (best ~1.38 cm). Modified-Fick cardiac-output estimate was *not* clinically adequate. The calibration requirement means it is not fully non-invasive.
- **Integration insights:** Clinical-grade evidence NIRS can track SvO₂ intra-operatively; lands in the "useful for trending, not yet absolute" regime that motivates the Topic-2 vessel-resolving program.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed)*
- **Year / Venue:** J. Cardiothorac. Vasc. Anesth. line; Mespere LifeSciences VO100. Corpus id S1053-0770(23)00782-6. Registered validation: NCT04624009 (jugular NIRS SjvO₂ vs ScvO₂, ICU); NCT04778150 (liver transplantation).
- **Link:** https://www.jcvaonline.com/article/S1053-0770(23)00782-6/fulltext
- **Relevance:** **7/10.** Commercial transcutaneous jugular-NIRS device explicitly targeting non-invasive ScvO₂.
- **Novelty / status:** Places a NIRS optode over the IJV to estimate central venous saturation; validation trials against sampled ScvO₂ continue. The lowest-barrier commercially available route to the §1.1/§2.1 endpoint.
- **Integration insights:** The deployed-hardware baseline the research devices must beat; its known limits (anatomy dependence, tissue-signal contamination) are the ones §2.1–§2.2 attack with vessel resolution and fluence correction.

### 1.5 — Proof-of-Concept Non-Invasive Estimation of Peripheral Venous Oxygen Saturation (arterio-venous compliance pulse-modulation) *(previously surfaced — foundational method ancestor; re-confirmed)*
- **Year / Venue:** 2017 · *BioMedical Engineering OnLine* 16:60; DOI 10.1186/s12938-017-0351-x; PMC5437414.
- **Link:** https://pmc.ncbi.nlm.nih.gov/articles/PMC5437414/
- **Relevance:** **6.5/10.** Peripheral venous sO₂ via induced venous pulsation; method ancestor of the e-tattoo / cuff-modulation wearables.
- **Novelty:** Exploits the arterial-vs-venous compliance difference to make venous blood pulsatile, then reads the induced PPG for a regional venous-sO₂ calibration (8 volunteers; SpvO₂ ≈ 3.1 ± 4.2 % below arterial).
- **Integration insights:** The physical principle underneath the UT-Austin arterial+venous e-tattoo line and the §1.1 IJV pulsation sensor — induce or isolate a venous-specific pulsatile signal, then apply dual-wavelength oximetry.

> **⭐ New to corpus this run (Topic 1) — logged below the ranked five, honest low-to-moderate venous relevance:**
>
> - **⭐ NEW — AI-Enhanced High-Density NIRS Patch for Real-Time Brain Layer Oxygenation Monitoring in Neurological Emergencies.** Minsu Ji et al. (10 authors). **2025** (submitted 6 Nov 2025) · **arXiv 2511.05612**. https://arxiv.org/abs/2511.05612 — **Relevance 5/10.** A high-density NIRS patch (2 laser sources × 4 wavelengths: 725/780/850/940 nm) with a neural network trained on MRI-derived head models + photon-transport simulation to recover **layer-specific cortical oxygenation**, reporting R² = 0.913 vs R² = 0.469 for conventional spatially-resolved spectroscopy *in simulation*. **Tissue-level StO₂, not true venous**, and results are simulation/phantom (no in-vivo/animal venous reference). *Why logged:* the depth-/layer-separation problem it attacks is the same obstacle facing non-invasive venous optics (isolating a deep venous compartment from overlying tissue), so the learned, anatomy-aware forward-model approach is methodologically transferable to venous unmixing. ⚠ Journal version not confirmed; in-vivo validation absent.
> - **⭐ NEW — From Trends to Waveforms: A Review of Emerging Temporal Analysis Methods in Diffuse Optical Neuromonitoring.** *Journal of Applied Physiology* **2026**; DOI 10.1152/japplphysiol.90004.2026. https://journals.physiology.org/doi/pdf/10.1152/japplphysiol.90004.2026 — **Relevance 4.5/10** (review/context). Surveys waveform- and temporal-analysis methods in diffuse optical neuromonitoring (moving beyond trend-only CW-NIRS toward pulsatile/waveform features). *Why logged:* waveform/pulsatility analysis is exactly the lever the venous-pulsation devices (§1.1, §1.5) and e-tattoo work rely on to separate venous from arterial signal; a current methodological review is useful orientation. ⚠ **[metadata partially unverified]** — author list could not be confirmed from snippets (a follow-up search surfaced an unrelated Neurophotonics roadmap); title/venue/DOI taken directly from the physiology.org result link.

**Topic 1 honesty note:** No new *true-SvO₂* measurement this run. The two new items are a simulation-stage cortical-StO₂ NIRS patch and a diffuse-optics methods review — adjacent, not on-target. Also re-confirmed and carried forward: the pediatric multisite-NIRS/Hoffman-index vs ScvO₂ clinical study (PubMed 41384916, first logged 2026-12-11, r ≈ 0.72); the sternal-PPG SvO₂ line (Springer s11517-026-03648-3); the ECC multi-optical SvO₂/hematocrit sensor (Optics Express 10.1364/OE.615247); and the **CRRT-integrated optical venous-oximetry Kidney-Week 2026 abstract** (ASN controlId 4556555; extracorporeal, bias 7.1 %, LoA −12.3/+26.4 %) — standing lead, not ranked, not independently re-verified as a full publication.

---

# Topic 2 — Optical imaging techniques for non-invasive venous blood oxygen

Ranked by relevance to **venous** (not arterial) oxygenation; vessel-agnostic technique included when directly transferable to venous, with the reason stated. **No new-to-corpus item entered the ranked five** — the imaging anchors carry forward, re-confirmed.

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 gold anchor; re-confirmed)*
- **Year / Venue:** 2023 · arXiv preprint (Caltech). **Link:** https://arxiv.org/abs/2303.10775
- **Relevance:** **9.5/10.** Combined photoacoustic + ultrasound; **true internal-jugular venous** sijvO₂ = 72 ± 7 % in 7 volunteers.
- **Integration insights:** The canonical demonstration that photoacoustics can reach a named deep vein non-invasively in humans; still the Topic-2 gold anchor and the modality benchmark for §2.2–§2.5.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced; re-confirmed)*
- **Authors:** Sastry et al. (Caltech). **Year / Venue:** 2026 · *Advanced Science* (Wiley); DOI 10.1002/advs.76366.
- **Link:** https://doi.org/10.1002/advs.76366
- **Relevance:** **9/10.** Estimates **radial-vein sO₂** (median 72.3 %, IQR 8.9 %) in 8 adults via dual-wavelength 3D PAT, using arterial sO₂ as a fluence prior; ex-vivo tissue tested to ~1.5 cm.
- **Integration insights:** The leading *2026* true-venous photoacoustic result; its fluence-via-artery strategy directly informs how to make venous unmixing quantitative at depth.

### 2.3 — Dynamic Microvascular Monitoring with a Miniaturized Omnidirectional Broadband Photoacoustic Imaging System (MOBILE) *(previously surfaced — first logged 2026-11-14; re-confirmed)*
- **Year / Venue:** 2026 · *Nature Communications*; article s41467-025-68190-6. **Link:** https://www.nature.com/articles/s41467-025-68190-6
- **Relevance:** **8/10.** Vessel-resolved PA that tracks hemoglobin and sO₂ **across the vascular tree during venous occlusion**, heating and squatting — venous dynamics directly captured.
- **Integration insights:** A compact, wearable-leaning PA platform demonstrating venous-occlusion sO₂ dynamics — a step toward portable venous oximetry and a bridge between the lab IJV/radial-vein PAT (§2.1/§2.2) and a deployable device.

### 2.4 — Visible-Light OCT Retinal Oximetry (ADS-vis-OCT + diffusion-/scattering-corrected pixel-wise mapping) *(previously surfaced — vis-OCT venous thread; re-confirmed)*
- **Anchors:** Adaptive Spectroscopic vis-OCT (ADS-vis-OCT, *Commun. Med.* 2023, s43856-023-00288-8; https://www.nature.com/articles/s43856-023-00288-8) + diffusion-corrected Beer-Lambert vis-OCT for retinal vessels (*Med. Biol. Eng. Comput.* 2026, 10.1007/s11517-026-03563-7; PubMed 42008039).
- **Relevance:** **7.5/10.** vis-OCT is the modality most able to resolve a **named retinal vein's** sO₂ (human arterial ≈ 95 %, venous ≈ 72 %); pixel-wise mapping moves beyond large-vessel averages.
- **Integration insights:** Per-vessel retinal venous oximetry with scattering-aware light transport; the correction physics is transferable to other optical venous models (incl. photoacoustic unmixing).

### 2.5 — Saccadic-Phase SFDI Retinal Oximetry *(previously surfaced; re-confirmed)*
- **Year / Venue:** indexed PubMed 41015611 (retinal oximetry platform built on Saccadic-Phase SFDI). **Link:** https://pubmed.ncbi.nlm.nih.gov/41015611/
- **Relevance:** **7/10.** Reports a **retinal venous oxygen-saturation analogue** differing significantly between controls and diabetic-retinopathy patients (p = 0.007); detects oxygenation changes below 3 % from two phase-shift snapshots.
- **Integration insights:** Brings SFDI's spatial-modulation advantage to venous retinal oximetry; the sub-3 % sensitivity is the kind of resolution a clinical venous-trend monitor needs.

> **⭐ New to corpus this run (Topic 2) — logged below the ranked five, honest low venous relevance:**
>
> - **⭐ NEW — Quantitative Optical Property Mapping of the Periocular Region Using Spatial Frequency Domain Imaging.** Ediriwickrema LS, An MB, Kirk SD, … Durkin AJ (corresponding), et al. (UC Irvine / Beckman Laser Institute). **2026** · *Journal of Biomedical Optics* **31**(9):096005; DOI 10.1117/1.JBO.31.9.096005. https://doi.org/10.1117/1.JBO.31.9.096005 — **Relevance 4/10.** Establishes **normative SFDI-derived optical properties (absorption/scattering)** of healthy periocular skin; imaging angle did not significantly affect estimates, while optical properties varied with skin tone. **Not venous-specific** — it maps optical properties, not venous sO₂. *Why logged:* SFDI natively yields StO₂/oxy-deoxy-Hb maps, and a validated normative periocular baseline (plus the skin-tone finding) is a prerequisite for any future SFDI venous-oximetry claim over the superficial periocular/facial venous network; the skin-tone dependence is directly relevant to oximetry bias. ⚠ Full author list truncated in snippets.

**Topic 2 honesty note:** The only new-to-corpus imaging item is SFDI metrology (periocular optical properties), not a venous measurement — logged honestly at 4/10. No new human in-vivo deep-vein PACT/vis-OCT paper appeared beyond the established §2.1–§2.5 set. Also re-confirmed and carried forward: the DL spectroscopic PA segmentation+sO₂ pipeline (arXiv 2512.15394); blood-mimicking dye phantoms (*Photoacoustics* 2026, FDA RST); sulfate PA phantoms (arXiv 2512.01458); frequency-domain PA microscopy (Lee et al., *Photoacoustics* 2026); PACT intravascular flow/oxygenation-heterogeneity visualization (BOE 15-5-2741); high-resolution hyperspectral retina systems and the POAG retinal-venous-oximetry meta-analysis (PubMed 42815832).

---

## Cross-topic synthesis

1. **The jugular remains the consolidating non-invasive venous site across modalities, and no new on-target venous paper moved that frontier this run.** The ranked fives are unchanged: IJV/EJV optical (§1.1–1.2) and photoacoustic (§2.1) on the neck; radial-vein PAT (§2.2) and retinal vis-OCT/SFDI (§2.4–2.5) as the peripheral vessel-resolved routes. A two-to-four-day window with no new true-venous publication is the normal cadence for this niche.

2. **This run's new items are all "enabling," not "endpoint," work — and they cluster on the field's two known bottlenecks.** (a) *Depth/compartment separation*: the AI-Enhanced high-density NIRS patch (§1.1-sidebar) uses an anatomy-aware learned forward model to recover layer-specific StO₂ — the same inverse problem as isolating a venous compartment from overlying tissue. (b) *Metrology/baselines*: periocular SFDI normative optical properties (§2-sidebar) give the reference ranges (and a skin-tone bias flag) that any SFDI venous-oximetry claim will need. Both slot alongside the prior phantom-standardization thread (dye/sulfate phantoms).

3. **Waveform/temporal analysis is being formalized as the lever for venous isolation.** The new J Appl Physiol review (§1.2-sidebar) surveys exactly the pulsatility/waveform methods that §1.1 (IJV pulsation gating) and §1.5 (induced venous pulsation) depend on — a sign the "separate venous by its distinct temporal/compliance signature" strategy is maturing into a recognized sub-method rather than one-off tricks.

4. **Honest state of the field (unchanged):** true non-invasive **absolute SvO₂** stays low-volume and early-stage. The on-target anchors are a handful of neck-vein (IJV/EJV) and peripheral-vein (radial, retinal) demonstrations; most adjacent 2026 output is tissue-level StO₂ surrogates, trend-not-absolute monitoring, technique/metrology advances, or reviews. The momentum continues to be in photoacoustic + vis-OCT/SFDI vessel resolution, fluence/scattering correction, learned forward models, and phantom/normative standardization — all enabling steps toward, not yet delivering, clinically validated non-invasive venous oximetry.

---
*Scan generated 2026-12-17 (UTC). Publisher pages were unreachable this run (network policy blocked all `WebFetch` egress, `getaddrinfo ENOTFOUND`); all metadata verified via WebSearch snippets only, with unverifiable fields flagged inline. New-to-corpus items this run: AI-Enhanced high-density NIRS patch (arXiv 2511.05612), "From Trends to Waveforms" diffuse-optics review (J Appl Physiol 2026), periocular SFDI optical-property mapping (JBO 2026) — all technique/tissue-level, logged with honest low-to-moderate venous relevance; no new true-venous measurement cleared dedup.*
