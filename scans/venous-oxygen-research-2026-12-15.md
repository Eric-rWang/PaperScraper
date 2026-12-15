# Venous Blood Oxygen Research Scan — 2026-12-15

**Scope:** (1) Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous oxygenation); (2) Optical imaging techniques for non-invasively obtaining venous blood oxygen (photoacoustic imaging/tomography, NIRS, diffuse optics, hyperspectral, OCT incl. visible-light OCT, SFDI).

**Method note / honesty disclaimer:** In this session outbound `WebFetch` to publisher hosts (`pubmed.ncbi.nlm.nih.gov`, `link.springer.com`, `doi.org`, `arxiv.org`, ScienceDirect, De Gruyter, Optica) is **blocked by the network policy** — every direct fetch returned `ENOTFOUND`. All metadata below was therefore verified only against **WebSearch result snippets**, not by loading the source pages. Items whose authors/venue I could not fully confirm this way are explicitly flagged **[metadata partially unverified]**. To fully verify the new items, those hosts need to be added to the session's allowed network domains.

**Corpus continuity:** The established anchors (IJV true-venous device, Mespere VO100 jugular NIRS, OPCAB mixed-venous NIRS, peripheral arterio-venous-compliance method, ECC multi-optical sensing; and on the imaging side the Caltech IJV photoacoustic paper, APM+ radial-vein oximetry, PACT intravascular flow visualization, ADS-vis-OCT, dynamic-multiple-scattering vis-OCT) have been re-confirmed many times and are carried forward below in condensed form. This run's effort went into **finding genuinely new work**, and it surfaced **5 items new to the corpus** plus **1 new journal version** of a previously surfaced paper.

---

## Topic 1 — Non-invasive monitoring of venous blood oxygen (SvO₂ / ScvO₂ / peripheral venous)

Ranked by relevance to **true non-invasive venous** oxygenation.

### 1.1 — Non-invasive, Continuous Venous Oxygen Saturation and Oxygen Extraction Estimation from the Internal Jugular Vein *(previously surfaced — flagship; re-confirmed this run)*
- **Authors:** (IEEE EMBC 2025 author group) — **Year:** 2025 — **Venue:** IEEE EMBC 2025 (proc. 11254941)
- **Link/DOI:** https://doi.org/10.1109/embc58623.2025.11254941 · https://pubmed.ncbi.nlm.nih.gov/41335695/
- **Relevance:** 9.5/10 — true IJV venous saturation + O₂ extraction, non-invasive, continuous.
- **Novelty:** Remains the most directly on-target true-venous (not tissue-level) non-invasive device in the corpus. Tested in a small healthy cohort (~6 adults); larger validation with blood-gas comparison still pending.
- **Integration:** Reference target for what "non-invasive true SvO₂ at a named vein" should deliver; the yardstick against which optical (Topic-2) venous methods are judged.

### 1.2 — ⭐ NEW TO CORPUS — Estimation of Venous Oxygen Saturation Through Non-Invasive Optical Sensing at the Jugular Veins
- **Authors:** Jordan F. Hill, Jake Campbell, J. Geoffrey Chase, Christopher G. Pretty — **Year:** 2024 — **Venue:** *Current Directions in Biomedical Engineering* (De Gruyter)
- **Link/DOI:** https://doi.org/10.1515/cdbme-2024-2072
- **Relevance:** 8.5/10 — pulse-oximeter-like optical probe aimed at **continuous SvO₂ at the external jugular vein**; genuine venous target.
- **Novelty:** A De Gruyter proof-of-concept (3 subjects) that correctly identifies the external-jugular-vein (EJV) waveform optically and returns an SvO₂ estimate within the healthy 60–90 % range. This is the **Canterbury (Chase/Pretty) group**, the same lineage as the corpus's peripheral arterio-venous-compliance method (§1.5) and a likely methodological precursor to the EMBC-2025 IJV flagship (§1.1). Though dated 2024, it had not been logged in prior scans.
- **Integration:** Fills a gap in the corpus — an explicit **optical (not photoacoustic) jugular-vein** approach, bridging Topic 1 (clinical venous targets) and Topic 2 (optical technique). Confirms a coherent research program is converging on the jugular as the most accessible deep venous site for non-invasive optics.

### 1.3 — 🔄 NEW JOURNAL VERSION — Monitoring Changes in Mixed Venous Oxygen Saturation Using Photoplethysmography on the Sternum *(previously surfaced as a proof-of-concept; a full journal version now appears)* **[metadata partially unverified]**
- **Authors:** (sternal-PPG / Näslund research line; exact author list unconfirmed from snippet) — **Year:** 2026 — **Venue:** *Medical & Biological Engineering & Computing* (Springer)
- **Link/DOI:** https://doi.org/10.1007/s11517-026-03648-3 · news write-up: https://bioengineer.org/?p=384408 (dated 2026-09-11)
- **Relevance:** 8/10 — tracks **mixed venous (SvO₂) changes** non-invasively via intraosseous sternal PPG.
- **Novelty:** The previously logged entry (first logged 2026-09-08) was a "Proof of Concept Study"; this `s11517-026-03648-3` DOI is a **Medical & Biological Engineering & Computing** article on the same sternal-PPG-for-SvO₂ concept — i.e. a more formal journal version/expansion of that line. The sternum is exploited because intraosseous marrow blood is a venous/arterial mixture; the method tracks *changes* rather than absolute SvO₂. Could not open the publisher page to confirm authors or whether it is identical to, or an extension of, the earlier proof-of-concept.
- **Integration:** Offers a peripheral, non-jugular access site for venous-weighted oxygenation — complementary to the jugular program (§1.1–1.2). Trend-monitoring (not absolute) framing is a recurring realistic positioning for non-invasive venous optics.

### 1.4 — A New Non-Invasive Method for the Assessment of Central Venous Oxygen Saturation (Mespere VO100 jugular NIRS) *(previously surfaced — commercial device; re-confirmed)*
- **Relevance:** 7.5/10 — commercial jugular NIRS targeting ScvO₂. **Venue/DOI:** carried forward from corpus.
- **Novelty/Integration:** Still the main **commercialized** non-invasive ScvO₂ reference point; grounds the academic work in a device that has reached clinical evaluation.

### 1.5 — Near-Infrared Spectroscopy for Estimating Mixed Venous Oxygen Saturation and Cardiac Output During Off-Pump CABG *(previously surfaced — first logged 2026-09-08; re-confirmed)*
- **Relevance:** 7/10 — prospective observational clinical validation of NIRS-derived mixed-venous estimation.
- **Integration:** Clinical-grade evidence that NIRS can track SvO₂ intra-operatively; supports the surrogate-monitoring use case.

> **Also noted (new-to-corpus but older / lower rank, not in ranked top-5):**
> - **Spatially-resolved NIRS for bedside shock monitoring vs ScvO₂** — *Biomedical Optics Express* 6(9):3431 (2015), https://opg.optica.org/boe/fulltext.cfm?uri=boe-6-9-3431 — portable SR-NIRS correlated with ScvO₂ at **r = 0.84**, concordance 0.80, in 25 shock patients. Relevance 6.5/10. **Tissue-level StO₂ surrogate, not true SvO₂**, but the strongest NIRS-vs-ScvO₂ correlation seen this run; a useful benchmark for peripheral surrogate performance.
> - Carried-forward anchors unchanged: **Proof-of-Concept peripheral venous (arterio-venous compliance pulse-modulation)**; **Multi-Optical Sensing for SvO₂/Hematocrit in extracorporeal circulation tubing** (first logged 2026-11-21).

**Topic 1 honesty note:** No *new December 2026* true-venous clinical publication surfaced. The new material is (a) a 2024 De Gruyter jugular-optics proof-of-concept not previously logged, and (b) a 2026 Springer journal version of the sternal-PPG line. Genuinely novel non-invasive **true-SvO₂** work remains low-volume; much of the adjacent literature is tissue-level StO₂ used as a surrogate (flagged as such above).

---

## Topic 2 — Optical imaging techniques for non-invasive venous blood oxygen

Ranked by relevance to **venous** (not arterial) oxygenation; arterial/vessel-agnostic technique included when directly transferable to venous, with the reason stated.

### 2.1 — Noninvasive In Vivo Photoacoustic Measurement of Internal Jugular Venous Oxygenation in Humans *(previously surfaced — Topic-2 anchor; re-confirmed)*
- **Year:** 2023 — **Venue:** arXiv preprint (Caltech) — **Link:** https://arxiv.org/abs/2303.10775
- **Relevance:** 9.5/10 — combined photoacoustic+ultrasound, **true internal-jugular venous** sijvO₂ = 72 ± 7 % in 7 volunteers.
- **Integration:** The canonical demonstration that photoacoustics can reach a named deep vein non-invasively in humans; still the Topic-2 gold anchor.

### 2.2 — Arterial Blood-Mediated Deep-Tissue Photoacoustic Oximetry (APM+): In-Vivo Human Radial-Vein sO₂ *(previously surfaced; re-confirmed)*
- **Year:** 2026 — **Venue:** *Advanced Science* (Wiley) — **Link/DOI:** https://doi.org/10.1002/advs.76366 · https://coilab.caltech.edu/documents/34878/Sastry-2026-AdvancedScience.pdf
- **Relevance:** 9/10 — estimates **radial-vein sO₂** (median 72.3 %, IQR 8.9 %) in 8 adults via dual-wavelength 3D PAT, using arterial sO₂ as a fluence prior.
- **Integration:** The leading *2026* true-venous photoacoustic result; its fluence-via-artery strategy directly informs how to make venous unmixing quantitative at depth.

### 2.3 — ⭐ NEW TO CORPUS — Deep Learning-Driven Quantitative Spectroscopic Photoacoustic Imaging for Segmentation and Oxygen Saturation Estimation
- **Authors:** Ruibo Shang, Sidhartha Jandhyala, Yujia Wu, Kevin Hoffer-Hawlik, Austin Van Namen, Matthew O'Donnell, Geoffrey P. Luke — **Year:** 2025 (posted) — **Venue:** arXiv preprint (Dartmouth / Luke group)
- **Link:** https://arxiv.org/abs/2512.15394 (PDF: https://arxiv.org/pdf/2512.15394)
- **Relevance:** 7.5/10 — vessel-agnostic technique **directly transferable to venous**: it jointly **segments vessels** and estimates their sO₂, so a segmented vein's saturation is a direct output.
- **Novelty:** Successor to the group's O-Net; a deep-learning spectroscopic PA pipeline that couples vessel segmentation with sO₂ regression, aiming to reduce reliance on explicit optical-fluence estimation (the dominant error source in PA oximetry). Posted Dec 2025 (arXiv ID 2512.*); no journal-ref confirmed.
- **Integration:** If the segmentation reliably separates arteries from veins, the fluence-robust sO₂ head gives per-vein saturation **without** the arterial-prior crutch used by APM+ (§2.2) — a different route to the same venous goal. Worth tracking for a venous-specific validation.

### 2.4 — ⭐ NEW TO CORPUS — Blood-Mimicking Dye Phantoms for Evaluating Photoacoustic Oximetry Accuracy
- **Authors:** Y. Zhou, Z. Wang, K. A. Wear, T. J. Pfefer, J. V. Jokerst, W. C. Vogt — **Year:** 2026 — **Venue:** *Photoacoustics* vol. 47, art. 100795 (also FDA Regulatory Science Tool)
- **Link/DOI:** https://doi.org/10.1016/j.pacs.2026.100795 · https://www.sciencedirect.com/science/article/pii/S2213597926000017 · FDA RST: https://www.fda.gov/medical-devices/regulatory-science-tools-catalog/blood-mimicking-dye-phantoms-evaluating-photoacoustic-imaging-devices
- **Relevance:** 7/10 — **metrology for venous-range sO₂**: standardized phantoms spanning sO₂ 40–100 %, i.e. squarely covering the venous 60–80 % band.
- **Novelty:** NIR organic-dye + polyacrylamide phantoms that reproduce blood's photoacoustic response at 750/850 nm; dye-based oximetry error (RMSE 4–18 %) tracks whole-blood error (RMSE 6–17 %). Now an FDA-recognized Regulatory Science Tool, giving the field a reproducible accuracy benchmark.
- **Integration:** Addresses the chronic "how accurate is a reported venous sO₂ really?" problem. A shared, regulatory-grade phantom standard is exactly what's needed to compare §2.1/§2.2/§2.3 venous claims on equal footing — and the explicit coverage of low-saturation (venous-range) values is the relevant part. Caveat from the related phantom literature: validity typically limited to vessel centers shallower than ~1.5 cm.

### 2.5 — ⭐ NEW TO CORPUS — Diffusion Correction of the Beer-Lambert Law in Visible-Light OCT for Retinal Vessels
- **Authors:** (not resolvable from snippet) — **Year:** 2026 (June) — **Venue:** *Medical & Biological Engineering & Computing* (Springer) **[metadata partially unverified]**
- **Link/DOI:** https://doi.org/10.1007/s11517-026-03563-7 · https://pubmed.ncbi.nlm.nih.gov/42008039/
- **Relevance:** 7/10 — **pixel-wise retinal sO₂ in arteries *and veins***; vis-OCT is the modality most able to resolve a named retinal **vein's** saturation.
- **Novelty:** Replaces the standard Beer-Lambert attenuation model with a **diffusion-corrected** light-transport model (motivated by the finding that vis-OCT in whole blood is dominated by multiply-scattered photons), enabling **pixel-wise** sO₂ maps rather than large-vessel averages. Validated by Monte-Carlo simulation + in-vivo human retina. Could not open Springer/PubMed to confirm authors or the venous-specific error figures.
- **Integration:** Directly advances the ADS-vis-OCT / dynamic-multiple-scattering vis-OCT thread already in the corpus (§carry-forward). Pixel-wise venous mapping is a step toward per-vessel venous oximetry; the scattering-correction insight is physically transferable to other optical venous-oximetry models (incl. photoacoustic unmixing).

> **Also noted (new-to-corpus but lower rank / secondary):**
> - **Sulfate phantoms to mimic NIR photoacoustic response of whole blood at selected O₂ saturations** — arXiv 2512.01458 (Dec 2025), https://arxiv.org/abs/2512.01458. Relevance 5.5/10 — another phantom/metrology contribution for calibrating PA oximetry across chosen (incl. venous-range) saturations; complements §2.4.
> - **Frequency-Domain Photoacoustic Microscopy with Resonant Transducer & Interferometric Modulation for high-reliability sO₂ imaging** — Lee et al., *Photoacoustics* 2026 (Caltech), https://coilab.caltech.edu/documents/34594/Lee-2026-Photoacoustics.pdf. Relevance 5/10 — demonstrates low-variance sO₂ imaging across oxy/mixed/deoxy blood states; technique-level, not venous-specific in vivo.
> - Carried-forward anchors unchanged: **PACT intravascular flow-pattern / oxygenation-heterogeneity visualization** (https://opg.optica.org/boe/fulltext.cfm?uri=boe-15-5-2741); **Adaptive Spectroscopic vis-OCT (ADS-vis-OCT)**; **Dynamic-multiple-scattering pixel-wise retinal oximetry vis-OCT** (first logged 2026-11-14); **Feasibility of continuous microvascular tissue oxygenation with discrete optical semiconductors** (first logged 2026-11-22).

**Topic 2 honesty note:** This was the more productive topic this run — three genuinely new items (DL spectroscopic PA, blood-mimicking dye phantoms, diffusion-corrected vis-OCT) plus two secondary phantom/microscopy contributions. Two of the five new items are **phantom/metrology**, not new venous measurements per se, but they are directly relevant because the field's bottleneck is proving venous-range accuracy. No new human in-vivo deep-vein PACT paper appeared beyond the established APM+ (§2.2) and the 2023 IJV anchor (§2.1).

---

## Cross-topic synthesis

1. **The jugular is consolidating as the preferred non-invasive venous site across both modalities.** Topic 1's new De Gruyter EJV optical probe (§1.2) and the EMBC-2025 IJV flagship (§1.1), together with Topic 2's photoacoustic IJV anchor (§2.1), converge on the neck veins as the most accessible deep venous target for non-invasive optics. The Canterbury (Chase/Pretty) group now visibly spans both the peripheral arterio-venous-compliance method and the jugular optical probe — a coherent program, not isolated one-offs.

2. **Fluence/light-transport correction is the shared obstacle — and it's being attacked from three directions at once.** APM+ (§2.2) uses an arterial sO₂ prior; the new DL spectroscopic PA method (§2.3) tries to sidestep explicit fluence estimation via learning; and the new diffusion-corrected vis-OCT (§2.5) replaces Beer-Lambert with a scattering-aware transport model. All three target the same root cause of biased **venous** (low-saturation) readings, where fluence errors bite hardest.

3. **Metrology is catching up to measurement.** Two new phantom contributions (§2.4 FDA-recognized dye phantoms; §2.1-sidebar sulfate phantoms) explicitly cover the venous 40–80 % saturation band. Standardized, regulatory-grade phantoms are the missing piece that will let the competing venous methods (§2.1/§2.2/§2.3/§2.5) be compared on equal, reproducible footing — a prerequisite for any of them reaching clinical validation.

4. **Honest state of the field:** true non-invasive **absolute SvO₂** remains low-volume and early-stage; most adjacent work is either (a) tissue-level StO₂ used as a surrogate (NIRS/thenar — correlations vary widely by device, r ≈ 0.39–0.84), (b) trend-rather-than-absolute monitoring (sternal PPG, §1.3), or (c) technique/metrology advances not yet demonstrated on a named deep vein. The 2026 momentum is strongest in photoacoustic + vis-OCT fluence/scattering correction and in phantom standardization, both of which are enabling rather than end-point results.

---
*Scan generated 2026-12-15 (UTC). Publisher pages were unreachable this run (network policy blocked `WebFetch`); all metadata verified via search snippets only, with unverifiable fields flagged inline.*
